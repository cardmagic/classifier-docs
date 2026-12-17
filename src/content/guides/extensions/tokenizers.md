---
title: "Tokenizers"
description: "Pass a tokenizer: to any classifier for word n-grams and Japanese or Chinese text."
category: extensions
order: 1
---

# Tokenizers

A tokenizer turns text into the terms a classifier counts. The `tokenizer:`
option is available in 3.0.0 and later. Classifier 3.0.0 requires Ruby 3.3 or
later. Every classifier uses the built-in
pipeline unless you pass `tokenizer:`. That pipeline downcases, strips
punctuation, drops stop words and short words, and stems. Pass your own
tokenizer to classify on word n-grams, on domain terms, or on languages that
do not put spaces between words, such as Japanese and Chinese.

```ruby
require 'classifier'

tokenizer = Classifier::Tokenizer::NGram.new(range: [1, 2])

Classifier::Bayes.new(:spam, :ham, tokenizer: tokenizer)
Classifier::LogisticRegression.new(:spam, :ham, tokenizer: tokenizer)
Classifier::LSI.new(tokenizer: tokenizer)
Classifier::KNN.new(k: 3, tokenizer: tokenizer)
Classifier::TFIDF.new(tokenizer: tokenizer)
```

The model uses the tokenizer everywhere it reads text: training, `untrain`,
streaming and batch training, and every query. Leave `tokenizer:` out and
nothing changes; each class still uses `word_hash` or `clean_word_hash` as
before.

A custom tokenizer replaces the whole pipeline. Lowercasing, stop words,
stemming, and short-word removal become its job, and the classifier's
`min_word_length` is ignored. The model still saves `min_word_length`.

## The Interface

A tokenizer is an object that includes `Classifier::Tokenizer` and defines
`tokenize`:

```ruby
class PipeTokenizer
  include Classifier::Tokenizer

  def tokenize(text)
    text.downcase.split("|")
  end
end

PipeTokenizer.new.tokenize("Ruby|Rails|ruby")
# => ["ruby", "rails", "ruby"]
```

`tokenize` returns the terms in order, repeats included, as strings. The
classifier does the counting and drops empty strings.

A lambda is not accepted, because it cannot be saved. Passing any object
without a `tokenize` method raises `ArgumentError`.

`config` returns the settings needed to rebuild the tokenizer: a hash of
`nil`, `true`, `false`, numbers, strings, and arrays and hashes of those. It
defaults to `{}`. To rebuild, the class method `from_config` calls
`new(**config)` with symbol keys; override it when `new` takes something
else.

## Built-in Tokenizers

`Classifier::Tokenizer::Default` is the built-in pipeline as an object, so you
can start from it and change one setting:

| Option | Default | Effect |
|:--|:--|:--|
| `min_word_length` | `Classifier.config.min_word_length` at construction | Drop words shorter than this |
| `stopwords` | `true` | Drop the stop words in `CORPUS_SKIP_WORDS`. `false` keeps them |
| `symbols` | `false` | Also keep runs of punctuation as terms, as `String#word_hash` does. `false` matches `String#clean_word_hash` |
| `stemmer` | `:porter` | `:porter2` stems with Porter2, the Snowball English stemmer, instead of Porter (3.2.0 and later) |

`Classifier::Tokenizer::NGram` joins adjacent terms of a base tokenizer with
`_`, the joiner TF-IDF's `ngram_range` uses. `range: [1, 2]` gives the single
words followed by the pairs. The base defaults to `Default.new`.

Both are frozen once built, so one instance can be shared between models and
threads.

TF-IDF still has its own `ngram_range`. Use one or the other: `tokenizer:`
with an `ngram_range` other than `[1, 1]` raises `ArgumentError`.

## Porter2 stemming

Since 3.2.0, classifier does not depend on the `fast-stemmer` gem. Its Porter
stemmer is part of classifier's own C extension, with a pure-Ruby fallback,
and the default stems are unchanged.

Porter2, the Snowball English stemmer, is optional. It is a later revision of
Porter's algorithm and keeps more words whole, such as "generously", which
Porter cuts to "gener":

```ruby
Classifier::Tokenizer::Default.new.tokenize("generously fairly")
# => ["gener", "fairli"]
Classifier::Tokenizer::Default.new(stemmer: :porter2).tokenize("generously fairly")
# => ["generous", "fair"]

classifier = Classifier::Bayes.new(:spam, :ham, tokenizer: Classifier::Tokenizer::Default.new(stemmer: :porter2))
```

Porter stays the default. The two stemmers give different terms, so a model
keeps the stemmer it was trained with. To switch a trained model to Porter2,
train a new model with the Porter2 tokenizer on the same data. A saved model
stores the stemmer with its tokenizer and uses it again when loaded.

`Classifier::Stemmer.porter(word)` and `Classifier::Stemmer.porter2(word)`
stem one word. `String#stem` is Porter.

## N-grams

The default pipeline treats "not good" as "good": "not" is a stop word. Keep
stop words and add word pairs, and "not_good" becomes a term of its own:

```ruby
keep_stop_words = Classifier::Tokenizer::Default.new(stopwords: false)
tokenizer = Classifier::Tokenizer::NGram.new(range: [1, 2], base: keep_stop_words)

tokenizer.tokenize("Not good")
# => ["not", "good", "not_good"]

classifier = Classifier::Bayes.new(:positive, :negative, tokenizer: tokenizer)
classifier.train(positive: ["A good movie", "Really good acting", "Good fun for everyone"])
classifier.train(negative: ["Not good at all", "The plot was not good", "Boring and not fun"])

classifier.classify("not good")
# => "Negative"
classifier.classify("good")
# => "Positive"
```

The same training with no tokenizer, or with `NGram` over the default base
(which drops stop words), classifies "not good" as "Positive". Keeping stop
words is also what makes "New York" one term. The default base drops "new"
as a stop word:

```ruby
Classifier::Tokenizer::NGram.new(range: [1, 2]).tokenize("The New York Times")
# => ["york", "time", "york_time"]

tokenizer.tokenize("The New York Times")
# => ["the", "new", "york", "time", "the_new", "new_york", "york_time"]
```

N-grams make the vocabulary larger, which costs memory and time, most of all
for LSI, whose term-by-document matrix grows with it. The
[benchmarks](#default-vs-word-n-grams) below compare `NGram` `[1, 2]` with the
default on two public datasets.

## Japanese and Chinese

The default pipeline splits on spaces, so a Japanese or Chinese sentence
becomes one term and every sentence looks different. Wrap a segmenter gem in
a tokenizer. This example uses
[`tiny_segmenter`](https://rubygems.org/gems/tiny_segmenter) for Japanese.
For Chinese, [`cppjieba_rb`](https://rubygems.org/gems/cppjieba_rb) works the
same way. Neither is a dependency of `classifier`; add the one you need to
your own Gemfile. The example below was run with tiny_segmenter 0.0.6.

The following example is marked `docs-check=skip` because `tiny_segmenter` is
an optional gem the reader installs, not a classifier dependency.

```ruby docs-check=skip
require "tiny_segmenter"

class JapaneseTokenizer
  include Classifier::Tokenizer

  def tokenize(text)
    TinySegmenter.new.segment(text).grep(/[[:alnum:]]/)
  end
end

JapaneseTokenizer.new.tokenize("野球の試合で、タイガースが勝った。")
# => ["野球", "の", "試合", "で", "タイガース", "が", "勝っ", "た"]

classifier = Classifier::Bayes.new(:sports, :politics, tokenizer: JapaneseTokenizer.new)
classifier.train(sports: ["野球の試合でタイガースが勝った", "サッカーの決勝戦は明日です"])
classifier.train(politics: ["首相が記者会見を開いた", "国会で予算案が可決された"])

classifier.classify("明日は野球の決勝戦")
# => "Sports"
classifier.classify("首相が国会で答弁した")
# => "Politics"
```

`grep(/[[:alnum:]]/)` drops the punctuation and whitespace segments.

With no gem at all, overlapping pairs of characters are a rough substitute:

```ruby
class CharacterPairTokenizer
  include Classifier::Tokenizer

  def tokenize(text)
    text.scan(/[[:alnum:]]+/).flat_map do |run|
      run.ascii_only? || run.length < 2 ? [run.downcase] : run.chars.each_cons(2).map(&:join)
    end
  end
end

CharacterPairTokenizer.new.tokenize("東京は日本の首都")
# => ["東京", "京は", "は日", "日本", "本の", "の首", "首都"]
```

These examples show that the terms reach the classifier. They make no claim
about accuracy on real Japanese or Chinese text; the benchmarks have no such
dataset.

## Save and Load

A model saves its tokenizer's class name and `config`, and rebuilds the
tokenizer from them when it loads. JSON files, `save`, `save_to_file`, and
checkpoints all follow these rules:

- The saved JSON has a `"tokenizer"` key only when the model has a tokenizer.
  Models without one, including every model saved by 2.7.2, save and load with
  the default pipeline as before.
- `config` must be JSON-safe, as described above. Override `from_config` when
  `new` takes something other than `**config`.

```ruby
require 'json'

class SplitTokenizer
  include Classifier::Tokenizer

  def initialize(separator: " ")
    @separator = separator
  end

  def tokenize(text)
    text.downcase.split(@separator)
  end

  def config
    { "separator" => @separator }
  end
end

classifier = Classifier::Bayes.new(:spam, :ham, tokenizer: SplitTokenizer.new(separator: "|"))
classifier.train(spam: "Buy|cheap|viagra")
classifier.train(ham: "Meeting|tomorrow")
classifier.storage = Classifier::Storage::File.new(path: "split.json")
classifier.save

JSON.parse(File.read("split.json"))["tokenizer"]
# => {"class"=>"SplitTokenizer", "config"=>{"separator"=>"|"}}

loaded = Classifier::Bayes.load_from_file("split.json")
loaded.classify("Buy|cheap")
# => "Spam"
```

- Saving raises `Classifier::TokenizerError` (a subclass of `Classifier::Error`)
  when the tokenizer does not include `Classifier::Tokenizer`, its class is
  anonymous, or its `config` is not JSON-safe. The messages are
  `Cannot save tokenizer BareTok: its class does not include Classifier::Tokenizer`,
  `Cannot save a tokenizer of an anonymous class`, and
  `Cannot save tokenizer BadConfigTok: config must be a Hash of JSON-safe values (nil, true, false, numbers, strings, arrays, hashes)`.
  Nothing is written, an existing file is left as it was, and the model stays
  `dirty?`.
- Loading looks the class up by name, walking only constants that are already
  defined. Require the file that defines a custom tokenizer before loading, or
  loading raises `TokenizerError` naming the class
  (`Saved model needs tokenizer MissingTokenizer; require it before loading`).
  A class that does not include `Classifier::Tokenizer` also raises
  (`Saved tokenizer NotATokenizer does not include Classifier::Tokenizer`), so
  a model file cannot instantiate an arbitrary class. There is no fallback to
  the default tokenizer: the saved counts, weights, or index were built from
  that tokenizer's terms, and scoring them with other terms would give wrong
  answers with no error.
- `restore_state` / `reload` / `from_json` load the tokenizer first, so a bad
  tokenizer leaves the model unchanged.
- `Marshal.dump` stores the tokenizer object itself. A tokenizer that holds
  something Marshal cannot dump, such as a lambda or an IO, raises Ruby's
  `TypeError`. JSON is the supported way to save a custom tokenizer.

## Threads

Bayes and logistic regression tokenize outside their internal lock, so
threads that train or query one shared model can call its tokenizer at the
same time. A tokenizer given to a shared model must be thread-safe. The
simplest way is to keep no state that changes after `initialize`, as the
built-in tokenizers do, or to build any helper objects inside `tokenize`, as
`JapaneseTokenizer` does above.

## Default vs Word N-grams

The tables below compare the default tokenizer with
`Classifier::Tokenizer::NGram.new(range: [1, 2])` over `Default.new`, from
[classifier PR #233](https://github.com/cardmagic/classifier/pull/233) on
master `acb9afd`. Protocol: [classifier#211](https://github.com/cardmagic/classifier/issues/211),
seed 42, `--load-checkout`, script SHA
`b8fe7a521abdc857e3f71704b2119e39c1860d52`, native LSI backend. The
four-decimal figures match the committed Markdown and the JSON at full
precision (JSON accuracy × test size is an integer in every row). See the
gem's [benchmarks/README.md](https://github.com/cardmagic/classifier/blob/master/benchmarks/README.md)
for the protocol, and these result files on `acb9afd`:

- [2026-12-06-classifier-checkout-b8fe7a5-sms.md](https://github.com/cardmagic/classifier/blob/acb9afdede6406c52f45e0bc5150e7ed096945c1/benchmarks/results/2026-12-06-classifier-checkout-b8fe7a5-sms.md) / [`.json`](https://github.com/cardmagic/classifier/blob/acb9afdede6406c52f45e0bc5150e7ed096945c1/benchmarks/results/2026-12-06-classifier-checkout-b8fe7a5-sms.json) (default)
- [2026-12-06-classifier-checkout-b8fe7a5-tokenizer-ngram-1-2-sms.md](https://github.com/cardmagic/classifier/blob/acb9afdede6406c52f45e0bc5150e7ed096945c1/benchmarks/results/2026-12-06-classifier-checkout-b8fe7a5-tokenizer-ngram-1-2-sms.md) / [`.json`](https://github.com/cardmagic/classifier/blob/acb9afdede6406c52f45e0bc5150e7ed096945c1/benchmarks/results/2026-12-06-classifier-checkout-b8fe7a5-tokenizer-ngram-1-2-sms.json)
- [2026-12-06-classifier-checkout-b8fe7a5-20ng.md](https://github.com/cardmagic/classifier/blob/acb9afdede6406c52f45e0bc5150e7ed096945c1/benchmarks/results/2026-12-06-classifier-checkout-b8fe7a5-20ng.md) / [`.json`](https://github.com/cardmagic/classifier/blob/acb9afdede6406c52f45e0bc5150e7ed096945c1/benchmarks/results/2026-12-06-classifier-checkout-b8fe7a5-20ng.json) (default)
- [2026-12-06-classifier-checkout-b8fe7a5-tokenizer-ngram-1-2-20ng.md](https://github.com/cardmagic/classifier/blob/acb9afdede6406c52f45e0bc5150e7ed096945c1/benchmarks/results/2026-12-06-classifier-checkout-b8fe7a5-tokenizer-ngram-1-2-20ng.md) / [`.json`](https://github.com/cardmagic/classifier/blob/acb9afdede6406c52f45e0bc5150e7ed096945c1/benchmarks/results/2026-12-06-classifier-checkout-b8fe7a5-tokenizer-ngram-1-2-20ng.json)

SMS Spam (stratified 80/20, seed 42; 4,460 train / 1,114 test):

| Algorithm | Tokenizer | Accuracy | Spam P | Spam R | Spam F1 |
| --- | --- | --- | --- | --- | --- |
| Bayes | default | 0.9811 (1093/1114) | 0.9267 | 0.9329 | 0.9298 |
| Bayes | n-gram 1–2 | 0.9767 (1088/1114) | 0.8917 | 0.9396 | 0.9150 |
| Logistic regression | default | 0.9767 (1088/1114) | 1.0000 | 0.8255 | 0.9044 |
| Logistic regression | n-gram 1–2 | 0.9758 (1087/1114) | 1.0000 | 0.8188 | 0.9004 |

20 Newsgroups bydate (11,314 train / 7,532 test):

| Algorithm | Tokenizer | Accuracy | Macro-F1 |
| --- | --- | --- | --- |
| Bayes | default | 0.7179 (5407/7532) | 0.6883 |
| Bayes | n-gram 1–2 | 0.7442 (5605/7532) | 0.7299 |
| Logistic regression | default | 0.7962 (5997/7532) | 0.7889 |
| Logistic regression | n-gram 1–2 | 0.8100 (6101/7532) | 0.8063 |

Deltas are full-precision JSON minus JSON, then rounded to four decimals:

- On 20 Newsgroups, n-grams **helped**: Bayes accuracy +0.0263, macro-F1 +0.0416; logistic regression accuracy +0.0138, macro-F1 +0.0174.
- On SMS, n-grams were **slightly worse**: Bayes accuracy −0.0045, spam F1 −0.0147; logistic regression accuracy −0.0009 (one message), spam F1 −0.0040.

Do not take this as "n-grams always help," or as a new default. The tokenizer
is opt-in. The default path was unchanged in #233, and the default runs
reproduced the committed baselines at full precision.

This comparison changes two things at once for Bayes and logistic regression.
Their default path (no `tokenizer:`) uses `word_hash`, which also counts runs
of punctuation and symbols as terms. The n-gram run used `NGram` over
`Default.new`, and `Default` defaults to `symbols: false`, which drops those
symbol tokens (the `clean_word_hash` path). The two effects were not measured
separately. LSI's default path already uses `clean_word_hash`, so for LSI the
only change would be the added bigrams. LSI was not part of this table: SMS
LSI was mixed, and LSI was not run on 20 Newsgroups for either tokenizer
because the n-gram term-document matrix would not fit in 15 GB RAM.

## Next Steps

- [Persistence](/docs/guides/persistence/basics) - Save and load a model, including its tokenizer
- [TF-IDF Basics](/docs/guides/tfidf/basics) - TF-IDF's own `ngram_range`, which cannot be combined with `tokenizer:`
- [Classifier Comparison](/docs/guides/choosing/comparison) - Choose an algorithm, then attach a tokenizer if you need one
