---
title: "Rails"
description: "Store a trained classifier in your Rails app's database with rails generate classifier:install."
category: persistence
order: 2
---

# Rails

`bin/rails generate classifier:install` adds database storage for trained classifiers to a Rails app. Use it when more than one process or server needs the same trained model. The generator needs Rails 7.2 or later. The gem does not depend on Rails, and `require "classifier"` loads no Rails code.

## Install

Add `gem "classifier"` to the Gemfile of your app, then run:

```bash
bundle install
bin/rails generate classifier:install
bin/rails db:migrate
```

The generator creates three files:

| File | Contents |
|:--|:--|
| `db/migrate/<timestamp>_create_trained_classifiers.rb` | The `trained_classifiers` table, with a unique `key` string and a `data` text column |
| `app/models/trained_classifier.rb` | The `TrainedClassifier` model, which validates that `key` and `data` are present and that `key` is unique |
| `app/models/classifier_storage.rb` | `ClassifierStorage`, a `Classifier::Storage::Base` subclass that stores one model for each key |

These files belong to your app, so you can change them. The generator has no options. Running it a second time leaves the existing files unchanged and does not add a second migration.

## Save and load a model

```ruby
classifier = Classifier::Bayes.new("Spam", "Ham")
classifier.train(spam: "Buy cheap pills now", ham: "Lunch meeting at noon")
classifier.storage = ClassifierStorage.new(key: "spam")
classifier.save

classifier = Classifier::Bayes.load(storage: ClassifierStorage.new(key: "spam"))
classifier.classify("cheap pills")
# => "Spam"
```

`load` raises `Classifier::StorageError` when no model has that key. If code can run before the first save, start a new model when no model exists:

```ruby
classifier = ClassifierStorage.new(key: "spam").exists? ?
  Classifier::Bayes.load(storage: ClassifierStorage.new(key: "spam")) :
  Classifier::Bayes.new("Spam", "Ham")
```

Train a new model and set its `storage` before you call `save`. A Bayes model that has categories but no training data raises `Classifier::NotFittedError` from `classify`. See [Errors before training](/docs/guides/bayes/basics#errors-before-training).

## Limits

- The gem's documentation says the generator is tested on SQLite only, with Rails 7.2 and 8.1.
- One row holds the whole model as JSON, and each `save` writes the whole model again. On MySQL the `data` column is a `mediumtext`, which holds up to 16 MB.
- The last write wins, and there is no locking. If two processes save the same key, the second save replaces the first.
- Each process keeps its own copy of the model in memory. To get a save from another process, call `reload`. If the copy has unsaved changes, call `reload!` to discard them.
- `save_checkpoint` and `load_checkpoint` work only with `Classifier::Storage::File`. With `ClassifierStorage`, `save_checkpoint` raises `ArgumentError` ("Checkpoints not supported for ClassifierStorage").

## Next Steps

- [Persistence Framework](/docs/guides/persistence/basics) - Storage backends, dirty tracking, and custom backends
- [Bayes Basics](/docs/guides/bayes/basics) - Train and classify
