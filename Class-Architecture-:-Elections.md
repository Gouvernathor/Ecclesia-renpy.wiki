This is the class hierarchy for election-related objects. Each of the primary titles is a base class of which the secondary titles are subclasses of - except for the return format of which there is no common base class.

## ElectionMethod

(located in the election_method module)

ElectionMethod is a class representing an election system as a whole (more precisely, the election system of an electoral district). It has one method, `election`, which takes a pool of citizens, each having opinions, and returns the number of seats each party won as a list of (party, number of seats) pairs.

The ElectionMethod constructor takes two arguments, one [voting method](#votingmethod), and one [attribution method](#attribution). What these are is described further down. The voting method's return_format needs to be the same as the attribution method's taken_format.

### Sortition

Sortition is an exception, in that it's a particular ElectionMethod which is not made of a separate voting method and attribution method... since there is no vote. Its constructor takes a number of seats to allocate, and the `election` method draws that many citizens among the pool, giving each one a seat. As a special case, it returns a list of (citizen, n_seats) pairs, and so may not be supported by code expecting party instances.

## Vote formats

These need to be addressed before we go on to attribution methods. Due to their very dissimilar nature, voting methods return the votes in different formats. There are three, listed in the `results_format` module. In addition, the `results_format.formats` object contains them all so you can do, for example, `isinstance(thingy, result_format.formats)`.

### SIMPLE

This is a {party : number of votes} dict. Yes, just as the name says.

### ORDER

This is an iterable of iterables. The inner iterables are ordered lists of parties, and each inner iterable is for one ballot. The parties in each ballot are listed by order of preference (favorite coming first). In the future, this could be expanded to be {ordered tuple of parties : count} dicts, to compress the data for large elections with many repeated identical ballots.

### SCORES

This is a {party : iterable} dict. Each iterable is a list of integers, representing the number of times the party has been given the grade matching the element number... Yeah, let's give an example.

{PS : (0, 2, 9, 1)} indicates that the PS party received 0 time the worst grade, 2 times the middle-bad one, 9 times the middle-up one, and 1 time the best one.

Every iterable should have the same length, it's an error if they're not.

## VotingMethod

(located in the voting_method module)

VotingMethod is an abstract/mixin class representing the way people vote. The constructor of this base class doesn't take arguments, although some subclasses may. It has one method, `vote`, which takes a pool of citizens, and returns the result of the vote as one of results_format. The format each actual voting method returns is stored as the `return_format` **class** attribute of the subclass (it's None for VotingMethod itself, since it's an abstract base class).

It has one other class attribute, `name`, which is required for a subclass to be instanciable (it's also None for VotingMethod itself). Giving a subclass a name makes it be stored in the `voting_methods` list - although that behavior may be changed in the future to match the Attribution one.

Four subclasses of VotingMethod are included - which doesn't mean all four are actually implemented.

### SingleVote

Each voter given in the pool casts one vote for one of the available candidates, or for none of them (that doesn't happen in the default implementation, although this could change in the future).

The return format is SIMPLE.

### OrderingVote

Each voter orders all, or a subset, of the available candidates. This implements the Ranking vote, also called Positional voting. The `order_all` attribute (currently unimplemented) sets whether the voters must rank *all* candidates or just a subset. Some attribution methods may require for all candidates to be ranked, and the return format doesn't allow for tied results. The current implementation always sorts all candidates, though.

The return format is ORDER.

### CardinalVote

Each voter gives a note, or grade, to each candidate. This implements the Score voting. The `grades` attribute sets the number of grades available. The class is currently unimplemented.

The return format is SCORES.

### ApprovalVote

Each voter approves or disapproves of each candidate. This implements the Approval voting. This is technically a subclass of CardinalVote, just as Approval Voting is a particular case of Cardinal vote where there's only two grades available, although the return format is not the same. It is also currently unimplemented.

The return format is SIMPLE.

## Attribution

(located in the attribution_method module)

Attribution is an abstract/mixin class representing the way seats are attributed to parties.

The constructor takes the `nseats` required argument, representing the number of seats to allocate, and the `randomobj` optional argument which takes an object which must implement python's random object interface and is used to resolve ties in a pseudo-random but deterministic way, and the `randomkey` optional argument which if given must be a valid seed for python's random.Random object, and will be the seed for a generated object generated at instanciation. At most one of randomkey and randomobj can be given. Not all subclasses use the random object, but no other tie-breaking method is used.

Attribution has one method, `attrib`, which takes the result of a vote, and returns a in iterable of (party, number of seats) pairs. The format each actual attribution method takes is stored as the `taken_format` **class** attribute of the subclass (it's None for Attribution itself, since it's an abstract base class).

It has one other class attributes : `name`, which is required for a subclass to be instanciable (it's also None for Attribution itself), but having one *doesn't* make it be stored in the `attribution_methods` list. Instead, a subclass must be decorated with `attribution_method.listed_attrib` to get listed.

Some subclasses can fail under certain conditions (such as the infamous Condorcet method, or a Supermajority method), in this case, their `contingency` instance argument should be set to another attribution method, which will be given the same vote results. The contingent attribution method can itself have another contingency, and so on.

### Plurality

The taken format is SIMPLE. The party with the most votes wins *all* the seats. This represents the First-past-the-post system. If the number of seats is higher than 1, it's similar to the winner-takes-all system in american presidential elections (at the state level).

### SuperMajority

The taken format is SIMPLE. The constructor takes a `threshold` required keyword argument, and the class should be given a `contingency` attribute. If no party reaches the threshold, the contingency method is used. The winner takes all the seats.

### InstantRunoff

The taken format is ORDER, and doesn't require that each ballot ranks all candidates. If a party has more than half of the first-preference votes, it wins (as per the previous methods, the winner takes all of the seats). If no party has that many first-place votes, the party with the least first-place votes is eliminated, and the second-preference votes of the voters who voted for that party are counted as being first-place votes. The operation is repeated until a winner is found. There is no contingency.

### Borda

The taken format is ORDER. If there are k parties, each party gets k points for each first-place vote, k-1 points for each second-place vote, and so on. The party with the most points wins (as per the previous methods, the winner takes all of the seats). There is no contingency.

### Condorcet

The taken format is ORDER, and it further requires that each ballot ranks all of the candidates (in this implementation at least). The parties are taken face-to-face with one another, and for each face-to-face the number of ballots preferring each of the two is counted and determines the winner of the face-to-face. If a party wins all the face-to-faces, it wins (as per the previous methods, the winner takes all of the seats). If no party wins all the face-to-faces, the contingency method is used.

### AverageScore

The taken format is SCORES. All the scores for each party are averaged, and the one with the best average gets all the seats.

### MedianScore

The taken format is SCORES. This is also called Majority Judgment. The medians of all the scores for each party are computed, and the party with the best median gets all the seats. If there's a tie, the non-winners are removed, and the contingency which defaults to the AverageScore is called.

### Proportional

This is an abstract class, used for instancechecks, which all proportional attribution methods should inherit from. All the implemented ones take the SIMPLE format.

#### HighestAverages

This implements the highest-averages method for proportional apportionment, also called the divisors method. The implementation is currently the D'Hondt method (but that may change in the future). It works by successive iterations - one per seat to fill - in which a seat is given to the party maximizing the `votes/(current_seats+1)` ratio.

#### LargestRemainder

This implements the largest-remainder method for proportional apportionment, in the form of the Hare method. It works by first computing the `votes/total_votes` ratio for each party. Each party is given the integer part of that ratio, and the remainder is stored. The party with the largest remainder is given a seat, and the process is repeated until all the seats are filled.

### Randomize

The taken format is SIMPLE. It randomly takes a ballot and gives a seat to the party it represents, until all the seats are filled. It's an alternative to the Sortition election method, which is less realistic but results in parties being seated, rather than individual citizens.
