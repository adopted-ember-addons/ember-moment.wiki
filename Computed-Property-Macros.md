New to 6.0.0, is the ability to compose computed property macros together in a way familiar with Moment's API.  All of the arguments should be supported in the exact order of the documentation provided by moment.

Supported APIs:
* `format`
* `moment`
* `locale`
* `fromNow`
* `toNow`
* `duration`
 * `humanize`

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