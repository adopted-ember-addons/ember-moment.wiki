New to 6.0.0, is computed property composition to allow for an API familiar with moment.  All of the computeds should support all the arguments, in the same order, as detailed in the [moment API](http://momentjs.com/docs/).

Supported APIs:
* `ember-moment/computeds/format` similar to `moment().format()`
* `ember-moment/computeds/moment` similar to `moment())`
* `ember-moment/computeds/locale` similar to `moment.locale()`
* `ember-moment/computeds/fromNow` similar to `moment().fromNow()`
* `ember-moment/computeds/toNow` similar to `moment().toNow()`
* `ember-moment/computeds/duration` similar to `moment.duration()`
 * `ember-moment/computeds/humanize` similar to `duration.humanize()`

## Moment/Format/Locale

```js
import momentComputed from 'ember-moment/computeds/moment';
import format from 'ember-moment/computeds/format';
import locale from 'ember-moment/computeds/locale';

export default Ember.Component.extend({
  moment: Ember.inject.service(),
  createdOn: new Date('01/02/2016'),
  createdOnFormatted: format(locale(momentComputed('createdOn'), 'moment.locale'), 'MMMM DD, YYYY')
});
```

## From Now

```js
import momentComputed from 'ember-moment/computeds/moment';
import fromNow from 'ember-moment/computeds/from-now';

export default Ember.Component.extend({
  computedFromNow: fromNow(momentComputed('12-25-1995', 'MM-DD-YYYY'), false), // -> '2 years ago
});
```

## To Now

```js
import momentComputed from 'ember-moment/computeds/moment';
import fromNow from 'ember-moment/computeds/from-now';

export default Ember.Component.extend({
  computedToNow: toNow(momentComputed('12-25-1995', 'MM-DD-YYYY'), false), // -> 'in 20 years'
});
```

## Duration/Humanize

```js
import duration from 'ember-moment/computeds/duration';
import humanize from 'ember-moment/computeds/humanize';

export default Ember.Component.extend({
  moment: Ember.inject.service(),
  computedDuration: humanize(duration(10, 'hours')), // -> '10 hours'
  globalLocalizedDuration: humanize(locale(duration(10, 'hours'), 'moment.locale')), // -> '10 hours'
  globalLocalizedDuration: humanize(locale(duration(10, 'hours'), 'fr')), // -> '10 heures'
});
```