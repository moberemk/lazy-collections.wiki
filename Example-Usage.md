# Example Usage

All examples below are assumed to begin in the following state:

```php
$original_data = [
    ['id' => 1, 'name' => 'Joe'],
    ['id' => 2, 'name' => 'Jane'],
    ['id' => 3, 'name' => 'Ramirez']
];
$collection = new IteratorWrapper($original_data);
```

## Map

The Map operation is used when you want to modify all of the values within a collection

```php
$data = $collection->map(function($row) {
    return $row->name;
})->execute();

$this->assertEquals($data, ['Joe', 'Jane', 'Ramirez']);
```

## Each

The each operation is a convenient way to iterate over everything in the collection without modifying the collection.

```php
$data = $collection->each(function($row) {
    return $row->name;
})->execute();

$this->assertEquals($original_data, $data);
```

That said, note that this DOES allow you to modify objects in a collection because they're passed by reference into the callback function. So watch for that.

```php
$data = $collection->each(function($row) {
    $row->name = 'Fake';
})->execute();

$this->assertEquals($original_data, [
    ['id' => 1, 'name' => 'Fake'],
    ['id' => 2, 'name' => 'Fake'],
    ['id' => 3, 'name' => 'Fake']
]);
```
## Filter

Filter runs through a collection and removes any elements which don't match the given check callback; `reject` is the inverse behavior, only keeping elements which don't pass the test.

```php
$data = $collection->each(function($row) {
    return $row->name === 'Ramirez';
})->execute();

$this->assertEquals($data, [
    ['id' => 3, 'name' => 'Ramirez']
]);
```

## Take

The `take` operation will limit the size of the returned collection, taking a slice starting from the first row. This can be composed with operations such as `filter` to only take a subset of given items.

```php
$data = $collection->filter(function($row) {
    return $row !== 'Joe';
})->take(1)->execute();

$this->assertEquals($data, [
    ['id' => 2, 'name' => 'Jane'],
]);
```

## Sort

Sorts based on a given comparator function. This can be composed with other operations such as `take` or `map` easily

```php
$data = $collection->sort(function($a, $b) {
    return strcmp($a->name, $b->name);
})->map(function($row) {
    return $row->name;
})->take(2)->execute();

$this->assertEquals($data, ['Jane', 'Joe']);
```

## Group By/Index By

This is a pretty easy way to handle grouping a collection; both functions are equivalent, turning the given iterator into a keyed hash with the key determined by the given callback method. The key difference is in the result:

- `groupBy` creates a hash of Collections for objects which resulted in a similar key
- `indexBy` creates a hash of elements based on the calculated key, retaining only the **last** elements to match that key

```php
$data = $collection->groupBy(function($row) {
    return substr($row->name, 0, 1);
});

$this->assertEquals($data, [
    'J' => new IteratorWrapper([
        ['id' => 1, 'name' => 'Joe'],
        ['id' => 2, 'name' => 'Jane']
    ]),
    'R' => new IteratorWrapper([
        ['id' => 3, 'name' => 'Ramirez']
    ])
]);

$data = $collection->indexBy(function($row) {
    return substr($row->name, 0, 1);
});

$this->assertEquals($data, [
    'J' => ['id' => 2, 'name' => 'Jane'],
    'R' => ['id' => 3, 'name' => 'Ramirez']
]);
```

## Find

TODO

## First

TODO

## Every/Some

TODO

## Reduce

TODO