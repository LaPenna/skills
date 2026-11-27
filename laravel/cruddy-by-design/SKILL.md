---
name: cruddy-by-design
description: "Use this skill whenever designing, writing, or reviewing Laravel controllers and routes, especially when a controller grows beyond the seven REST actions (index, create, store, show, edit, update, destroy) or gains custom actions like publish, subscribe, updateCoverImage, or listEpisodes. Triggers when deciding how to model a new controller, whether to add a custom controller action, extracting a domain resource (subscriptions, published state, cover images) from an overloaded controller, or refactoring controllers to be smaller. Core idea: never write custom actions; the seven REST actions are the ceiling per controller, and a custom action is a signal that a new resource controller should be extracted."
---

# Cruddy by Design

Controllers should be limited to the seven REST actions. Based on Adam Wathan's Laracon US 2017 talk of the same name, with companion code in [`adamwathan/laracon2017`](https://github.com/adamwathan/laracon2017).

## The Rule

Never write custom actions. Stick with the seven basic REST actions per controller:

| Verb | Action |
| --- | --- |
| GET `/resource` | `index` |
| GET `/resource/new` | `create` |
| POST `/resource` | `store` |
| GET `/resource/{id}` | `show` |
| GET `/resource/{id}/edit` | `edit` |
| PUT/PATCH `/resource/{id}` | `update` |
| DELETE `/resource/{id}` | `destroy` |

A custom action is a code smell: it suggests a domain concept is hiding in an overloaded controller and wants extracting into a controller of its own.

## Resources Are Not Eloquent Models

A resource does not need a database table. If a model field is edited independently, treat it as another resource. New pivot records mean a new controller. A cover image, a subscription, or a published state are all valid resources with their own controllers.

## Decision Heuristic

When choosing how to model an action, ask: **"What do I have now that I didn't have before?"**

- Creating something new → `store` on a resource controller.
- Removing something → `destroy`.
- Changing a resource's state → a new resource controller representing that state (e.g. `PublishedPodcastsController`).
- Navigating a nested collection → `index` on a nested resource controller (e.g. `PodcastEpisodesController`).

## Worked Example: A Podcast App

An overloaded `PodcastsController` that accumulated everything podcast-related:

```php
get /podcasts                        -> PodcastsController@index
get /podcasts/new                    -> PodcastsController@create
post /podcasts                       -> PodcastsController@store
get /podcasts/{id}                   -> PodcastsController@show
get /podcasts/{id}/edit              -> PodcastsController@edit
patch /podcasts/{id}                 -> PodcastsController@update
delete /podcasts/{id}                -> PodcastsController@destroy
get /podcasts/{id}/episodes          -> PodcastsController@listEpisodes
post /podcasts/{id}/update-cover-image -> PodcastsController@updateCoverImage
post /podcasts/{id}/subscribe        -> PodcastsController@subscribe
post /podcasts/{id}/unsubscribe      -> PodcastsController@unsubscribe
post /podcasts/{id}/publish          -> PodcastsController@publish
post /podcasts/{id}/unpublish        -> PodcastsController@unpublish
```

Refactored by extracting each hidden concept into its own resource controller:

```php
get /podcasts/{id}                   -> PodcastsController@show
get /podcasts/{id}/edit              -> PodcastsController@edit
patch /podcasts/{id}                 -> PodcastsController@update
delete /podcasts/{id}                -> PodcastsController@destroy
get /podcasts/{id}/episodes          -> PodcastEpisodesController@index
get /podcasts/{id}/episodes/new      -> PodcastEpisodesController@create
post /podcasts/{id}/episodes         -> PodcastEpisodesController@store
put /podcasts/{id}/cover-image       -> PodcastCoverImageController@update
post /subscriptions                  -> SubscriptionsController@store
delete /subscriptions/{id}           -> SubscriptionsController@destroy
post /published-podcasts             -> PublishedPodcastsController@store
post /published-podcasts/{id}        -> PublishedPodcastsController@destroy
```

`PodcastsController` drops from 13 methods to 4, and the extraction reveals real domain concepts: episodes, cover images, subscriptions, and published state each become first-class resources.

## Application

- For route binding, resource route registration, and scoped bindings, also read the `laravel-best-practices` skill's `rules/routing.md`.
- When the extracted controller has a single job, prefer a single-action `__invoke` controller (Laravel's documented pattern) over a full resource controller.
- Search, sorting, and filtering are not custom actions: keep them in `index()` via query parameters.
