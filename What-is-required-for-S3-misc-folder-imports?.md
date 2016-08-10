###S3 Imports

While we can never account for all edge cases, we _can_ develop an import strategy for the majority of issues. _Things will break and we will fix them._ Here is a brief rundown of what is required of `.geojson` files placed in the `whosonfirst.mapzen.com` S3 misc folder:

###We must **always** have the following attributes:

* **id**: _(`wof:id`)_
* **placetype**: _(`wof:placetype`)_
* **name**: _(`wof:name`)_
* **country**: _(ideally: `iso:country` / otherwise: `wof:country`)_
* **parent id**: _(`wof:parent_id`)_


###We should **not** include the following:

* **Un-prefixed attribute headings** _(ex: `name`, `parent`, or `id`)_
* **Descendant ids** _(we don’t need to include child ids)_

###For features parented by multiple features:

* **Do not include a valid `wof:parent_id` of one of the parent records.**
* **Instead, include one of the following values:

* `-1` (unknown, needs review)
* `-2` (shrug, its complicated)
* `-3` (its contested, but its not disputed.. it could be any of these // warm, fuzzy version of -2)
