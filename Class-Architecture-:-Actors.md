This is the class hierarchy for and around objects having opinions (along with [some related functions](#Functions) at the end of the file).
Everything listed here is located in the `actors` module.

## House

The House class represents one full house of parliament. It can contain members with diverse election types (such as in the italian houses), but all members' terms expire at the same time (such as the french or american senates).

The constructor takes two required arguments : `name` and `circos`. It takes three optional arguments : `members`, a dict of the form `{party:n_seats}`, `election_period`, an integer number of months defaulting to 48, and `majority`, a qualified majority required to pass a bill in this house (60 for the US senate, sort of) which defaults to `.5`.

It has a `displayable` method which takes arbitrary arguments and passes them to `newarch`, which can be found [here](https://github.com/Gouvernathor/renpy-ParliamentDiagram). It returns an instance of Newarch, which is a Displayable.

The House class has the readonly `seats` property, which returns the total number of seats across all electoral districts. The `circos` argument ("circonscription" means "electoral district" in french) takes a list of triplets of the form `(nseats, electoral_method, [citizens])`, and the `members` attribute defaults to `{None : self.seats}`. `members` is writable, but it's usually filled indirectly using the `election` method.

The `election` method takes no argument, it triggers an election in each electoral district of the `circos` attribute and stores the result in the `members` attribute (as well as returning the result).

## Executive

The Executive class is a subclass of House which represents the executive branch. Its constructor takes these required arguments : `origin` which is the House whose majority the executive reflects, or "people" for a direct election, and `vetopower`, a boolean which sets whether the executive has a veto power on the bills passed by the houses. The optional arguments are `vetoverride` which is either False if the veto is final, or an iterable of Houses if each of these houses must override, or "join" if the whole pool of house members (with one vote each) must override the veto ; and `supermajority` which sets the threshold required to override the veto (in each House of vetoverride). It also takes the House's arguments as keyword arguments (including the required ones). The `election_period` argument defaults to the period of the House it originates from, if any, or 60 months. The `circos` arguments also accepts an integer, in which case it will be turned into a proportional election in one single electoral district (if the origin is "people").

The Executive class provides the `veto` method, which takes a bill and returns whether the executive decides to veto it or not. The `majority` argument of the Executive object (which is inherited from House) is used at this point, and the members opposed need to reach that majority in order to veto the bill.

## HasOpinion

This is an abstract base class for objects having opinions. Some module-level variables set the particulars : there are `nopinions` different subjects (default to 5) on which a closed (yes/no) question is asked. This question can be agreed with `+opinmax` (defaults to 100) or disagreed with `-opinmax`, or any value in between.

The constructor takes three possible arguments. `opinions` take a list of `nopinion` values, each between `-opinmax` and `+opinmax` inclusive. If not provided, it takes a `randomobj` object, implementing the python random interface, with which the opinions list is generated. If not provided, it takes a `randomkey` which must be an accepted value of Random.seed, and with which a random object is created. `randomkey` defaults to None.

### Citizen

This is a voter in the election system. In addition to having opinions (and the same constructor as HasOpinion), it supports the `^` operator, which returns the amount of disagreement it has with another HasOpinion object. The return value is from 0.0 (total agreement) and has no upper bound for total disagreement, and the operator is meant to work with other Citizens, with Parties and with Bills. Be careful that not all types' comparisons work the same : given a citizen cita, and a party par and a citizen citb, with par and citb having the same `opinions` list, `cita ^ citb` will not be equal to `cita ^ par`. However, the operator is symmetric, so `hoa ^ hob` will always return the same value as `hob ^ hoa` no matter the value or subtype of hoa and hob.

### Party

In addition to the opinions and to supporting the `^` operator - although Party is not a subclass of Citizen - it takes a `name` required argument, and the `color` and `alignment` optional arguments.`color` and `alignment` set the same underlying value, and can be accessed and modified afterwards as attributes and properties. `argument` should be given a value between 1.0 and 0.0, although Parties constructed from a color may have an alignment value higher that 1.0. If a `color` is given, `alignment` is ignored, and if no `color` is given, one is generated from the alignment. An alignment of 0.0 matches a red color, and an alignment of 1.0 matches a blue or purple color. `Party.huemax` - a class attribute - is the hue of a color matching an alignment of 1.0, .66 is a pure blue and .75 is purple.

If neither is given, the alignment is calculated from the opinions, using a formula where opinions of lower indices have more influence and where lower value draw the alignment towards 0.

Party has a `generate` classmethod, taking an `npartis` required argument and a `pool` optional argument. It returns a list of `npartis` new Parties, whose opinions, while still partly random, will tend to follow the opinions of the Citizens passed in `pool`. To generate names for the parties, it draws from the `actors.partynamepool` tuple.

### Bill

The Bill class is meant to represent a bill including opinions-like values on each subject, and be voted one by Houses and vetoed by Executives, but it's not implemented yet.

## Functions

### house_election_check

This takes `houzes`, a list of Houses (including Executive instances), and `elapsed`, a number of months defaulting to 0, and returns a list of the houses for which an election happens at that time.

### pollopinions

This takes a pool of citizens as a parameter (a list), and returns the exact distribution of every opinion. It returns a list of dicts, such that `rv[i][j]` will return the number of citizens having value `j` as an opinion on the subject `i`. In other words, there are `rv[i][j]` citizens for which `cit.opinions[i] == j`. With `0 <= i < nopinions` and `-opinmax <= j <= +opinmax`.