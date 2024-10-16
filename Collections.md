# Typesense collections
Collections are created within the Craft CMS through a config file. Copy over src/config.php and edit to get started with your collections.

## Config.php
Return an array with a keyed value collections. This key contains an array of all the collections you want to add. You can find all the supported Typesense Field Types here(opens new window)

Per array item, you will create a new TypesenseCollectionIndex. Here’s a basic example on how to achieve this

```
\percipiolondon\typesense\TypesenseCollectionIndex::create(
    [
        'name' => 'schools',
        'section' => 'schools.default', //section handle + entry type handle
        'fields' => [
            [
                'name' => 'title',
                'type' => 'string',
                'sort' => true,
            ],
            [
                'name' => 'slug',
                'type' => 'string',
                'facet' => true
            ],
            [
                'name' => 'handle',
                'type' => 'string',
            ],
            [
                'name' => 'post_date_timestamp',
                'type' => 'int32',
            ],
        ],
        'default_sorting_field' => 'post_date_timestamp', // can only be an integer,
        'resolver' => static function(\craft\elements\Entry $entry) {
            return [
                'id' => (string)$entry->id,
                'title' => $entry->title,
                'handle' => $entry->section->handle,
                'slug' => $entry->slug,
                'post_date_timestamp' => (int)$entry->postDate->format('U')
            ];
        }
    ]
)
->elementType(\craft\elements\Entry::class)
->criteria(function(\craft\elements\db\EntryQuery $query) {
    return $query->section('schools');
}),
```

## Collection fields
Name
The name is how the collection will be named in Typesense. If you’re using different indexes per environment, you would simply do this (if you’re using the default environment variable, you can change this to whatever suits in your .env file):

## Environment
'name' => App::env('COLLECTION_SCHOOLS')
Section
We need both the section and the entry type to defer the difference in our Typesense core to collect the data. Pick the section handle from within the Sections and take the entry type handle (also required when there’s only one entry type available).

## Fields
These are the fields that needs to be created within the document inside of an index. To get the available types, please check the [Field Types documentation](https://typesense.org/docs/0.23.0/api/collections.html#field-types). To learn more about the schema’s, you can read upon these on the [pre-defined schema documentation](https://typesense.org/docs/0.23.0/api/collections.html#with-pre-defined-schema)

Default sorting field
The documents will be sorted on this field by default. As a warning, you can only use int32 / float fields to sort upon.

## Resolver
This function will give each entry queries by the Section variable. You need to map the fieds you need within Typesense. Make sure you’re using the correct types, which means for example to format your datestamps to unix.

## Element type
Define which element from Craft CMS is used to provide the data. You can look up the [documentation](https://typesense.org/docs/0.24.0/api/collections.html#field-types) to map out the data

## Criteria
Define the query to fetch the data from within the Database. You can look at the Craft CMS documentation on how to fetch data from within PHP. You don’t have to define the ->all(), this is being handled within the plugin.

## Event hooks
Being able to do actions before / after documents are being synced or flushed. You can provide those with event hooks. There is a document array that's being sent within this event. Example below.

Important is to have both the sync and flush on the CollectionsController and DefaultController.
```
// empty the documents when flushing the document manager via control panel
Event::on(
    CollectionsController::class,
    CollectionsController::EVENT_BEFORE_FLUSH,
    static function (DocumentEvent $event) {
        // $event->document has al the information below:
        /*
            [
                'index' => 'blog', // the name of the index on Typesense
                'type' => 'Flush', // the action being done (can be Upsert as well)
            ]
        */
    }
);

// empty the documents when flushing the document manager via console (cronjob)
Event::on(
    DefaultController::class,
    DefaultController::EVENT_BEFORE_FLUSH,
    static function (DocumentEvent $event) {
        // $event->document has al the information below:
        /*
            [
                'index' => 'blog', // the name of the index on Typesense
                'type' => 'Flush', // the action being done (can be Upsert as well)
            ]
        */
    }
);
```

Different actions are:
```
CollectionsController::EVENT_BEFORE_FLUSH,
CollectionsController::EVENT_BEFORE_SYNC,
DefaultController::EVENT_BEFORE_FLUSH,
DefaultController::EVENT_BEFORE_SYNC,
```