# Updates for Version 8.0.1

*Page last updated: December 10, 2026.*

Interim up-to-date beta versions of the Tetrad launch JAR with the
updates listed below can be downloaded using this link in **py-tetrad**:

https://github.com/cmu-phil/py-tetrad/blob/main/pytetrad/resources/tetrad-current.jar

To download the beta version, click the link above and then click the
button with the downward-pointing arrow in the upper-right corner of the
page. This will save a file called **tetrad-current.jar**, which is a
launchable Tetrad interface JAR. You may rename this file if you wish to
distinguish versions.

------------------------------------------------------------------------

This release is mostly about making Tetrad dependable for real data
analysis. It adds a readable, text-only description of a session that can
be saved, read back in, and turned into a py-tetrad script; it replaces a
number of bare errors with messages that say what is missing and where to
supply it; and it makes the documented default of every parameter the
value that is actually used.

It also adds two latent-variable searches, BOSS-MD, which uses a score
and no tests, and FCIT-MC, which removes an edge only if the graph still
does well on the Markov checker; the tiered background knowledge of
Andrews, Spirtes, and Cooper (2020) as an option in the searches for a
PAG; a per-edge penalty for the scores for mixed and nonlinear data; the
LCD-NOD algorithm for latent structure in data gathered under several
regimes; covariance-matrix input and an effective sample size for RLCD;
loading of SEM instantiated models from XML and lavaan files; and
further controls for FCIT and the Star-FCI family.

Nine correctness fixes deserve attention before results are relied on.

-   **BOSS results differ from 8.0.0.** A defect in the multi-threaded
    move, present in every build since March 9, 2026, put a node one
    place short of the position found to be best. Because the algorithm
    wrappers also forced four threads, every BOSS run from the interface,
    py-tetrad, or the comparison framework was affected. See items 1 and
    2 under Bug Fixes.
-   **Required edges could be missing from the result** of BOSS, BOSS
    Top-K, GRaSP, and SP when the required edges formed a chain. See item
    4 under Bug Fixes.
-   **FCI's possible-D-SEP step** tested only one conditioning set per
    pair. See item 5 under Bug Fixes.
-   **Two data loaders dropped columns silently** when a file began with
    a comment line. See item 18 under Bug Fixes.
-   **Required edges could also be missing from the result of a search
    for a PAG:** GFCI, GRaSP-FCI, SP-FCI, BFCI, FCIT-ZM, and FCIT-SL.
    See item 31 under Bug Fixes.
-   **The Markov checker could report a correct PAG or MAG as violating
    Markov.** See item 32 under Bug Fixes. Fisher Z in the checker under
    the EM and pairwise missing-data policies was also wrong; see item
    33.
-   **The Degenerate Gaussian test (DG-LRT)** was not a likelihood ratio
    test for a discrete variable of three or more categories. See item
    34 under Bug Fixes.
-   **With tiers, BFCI, GFCI, GRaSP-FCI, SP-FCI, and FCIT conditioned on
    later variables,** and removed true adjacencies by doing so. See
    item 37 under Bug Fixes.
-   **The "definitely direct" and "possibly direct" edge marks of a PAG
    were the wrong way round.** See item 40 under Bug Fixes.

LCD-NOD, BOSS-MD, and FCIT-MC are marked experimental for this release,
as RLCD and the consolidated BFCI were in 8.0.0.

------------------------------------------------------------------------

# New features

## 1. Added readable session descriptions.

A session can now be saved as a plain text description with **File \>
Save Session Description...**. The description lists the session's boxes
in order, how they are connected, where they sit, which model each box
holds, and the choices made in it: the algorithm, test, and score of a
search, the settings of a simulation, the specification of a
discretization, the target and regressors of a regression, which rows a
selection keeps, how a split divides them, how a causal unmix box
divides them into components, what a grid search compares and how its
Markov checker is set, and so on.

Settings are reported against their registered defaults. A parameter
left at its default is not listed; one that was changed appears as
`Changed: name = value (default d)`. To make that possible, 79 settings
used by boxes other than Search were added to the parameter registry.
For data loaded from a file, the file name and the options chosen in the
Load Data dialog are recorded too.

The description is meant to be read: by a collaborator, in a methods
section, in a bug report, or by an LLM asked what an analysis did. It
holds no data and no results.

The menu item asks whether the description should be saved to a file or
copied to the clipboard, for pasting into a mail message.

------------------------------------------------------------------------

## 2. Added loading of a session from a description.

**File \> Load Session Description...** builds a new session from a
description, read from a file or pasted from the clipboard. Text around
a pasted description, as in a mail message, does no harm. The boxes,
connections, positions, and settings are recreated; the data are not,
since the description does not hold them. Each box keeps its description
until its model can be made, and applies it then, so that once data are
supplied the algorithm, test, score, and parameters come back as they
were. The loader reports what remains to be done and names any setting
it could not restore.

------------------------------------------------------------------------

## 3. Added export of a session as a py-tetrad script.

**File \> Save Session as py-tetrad Script...** writes a Python script
that repeats the session's searches through py-tetrad. The script calls
the same algorithm classes the interface uses, with the same test, score,
and parameters, reads data with the options recorded from the Load Data
dialog, and passes background knowledge as text. Each graph is printed,
and saved as a text file that a Graph box in Tetrad can load.

A box that changes data, such as one that discretizes, selects rows,
standardizes, or makes time-lagged data, is written as the box's own
step, run on the data from the box above with the settings the box had.
This is done for 34 kinds of data box that take their data from one data
box and hold one data set. Four of them draw random numbers, and the
script says that their data will not be the session's.

The export has limits, and a preview dialog states them before anything
is saved. It lists each box as written into the script, left for the
user to complete by hand, not run, or left out, and offers **Save
Script...** or **Cancel**. A simulation, a box that takes several data
boxes as input or holds several data sets, and a box that works from
what was selected by hand are not written as code; the script stops at
such a step with a `NotImplementedError` that says what is needed.

In testing, eleven searches across seven hand-built sessions gave the
same graph from the generated script as in the session, and 40 of 41
algorithms matched on a per-algorithm run. The one that differed,
LiNGAM, also differs from itself between runs of the same script. For 30
kinds of data-changing box, the data the step gave in a script run under
py-tetrad were the data the session's box held.

------------------------------------------------------------------------

## 4. Added the LCD-NOD algorithm for nonstationary data with latent variables.

**LCD-NOD**, following Dong et al. (ICML 2026), has been added to the
search interface. It runs RLCD in stratified mode over the domains named
by a domain column (phase 1), then identifies which latents and which
indicators change across domains (phase 2), using a one-factor
maximum-likelihood fit per cluster.

Stratified RLCD and LCD-NOD accept data with missing values and data
with a measurement ceiling. Each domain's covariance is estimated by the
chosen missing-data policy (EM, pairwise, or listwise) or by the censored
model, and those covariances drive both phases; the change test of phase
2 then uses a parametric bootstrap. The domain column may be discrete,
in which case it is recoded internally, so a mixed data set is accepted
when stratification is on.

LCD-NOD is marked **experimental**.

------------------------------------------------------------------------

## 5. Added covariance-matrix input to RLCD.

Both stages of RLCD are functions of the covariance matrix and the sample
size alone, so RLCD now accepts a covariance or correlation matrix and
gives the same result as the data it came from. Options that need the
rows themselves (a missing-data policy, stratification, pooling over
imputations, ceiling censoring) are refused by name with matrix input,
the stability summary is skipped with a note in the log, and the
non-Gaussian test for two-indicator latents is skipped.

------------------------------------------------------------------------

## 6. Added an effective sample size to RLCD and LCD-NOD.

A new `effectiveSampleSize` parameter calibrates every rank test and the
stage-1 score at once. It has two uses: discounting rows that are not
independent, such as repeated respondents or clustered samples, and
giving a tolerance for approximate rank deficiency on very large
samples, where exact tests reject everything. In stratified mode each
domain's sample size is scaled in proportion. The parameter is refused
together with a missing-data policy, ceiling censoring, or pooled
imputations, which set their own sample sizes.

------------------------------------------------------------------------

## 7. Added loading of SEM instantiated models from XML and lavaan files.

The SEM IM editor's File menu now has **Load SEM from XML...** and
**Load SEM from Lavaan...**, which replace the model in the box with one
read from the chosen file and show any warnings from the parser. This
makes it possible to bring a model estimated elsewhere into Tetrad for
display and further work.

An instantiated-model box with no parents can now be opened as an empty
SEM IM to load a file into: add the box, double-click it, choose SEM IM,
and then use the File menu.

The lavaan reader takes regressions, intercepts, variances and
covariances, and latent definitions, with values given as `0.5*x` or
`start(0.5)*x`. Constraints, defined parameters, thresholds, and group
vectors are skipped with a warning, and a parameter with no number gets a
fixed default and a warning. Two limits of the lavaan route: saving
rounds to the display format, four decimals by default, and a latent is
written as ordinary regressions, so it comes back as a measured variable.
XML is exact and keeps latents.

------------------------------------------------------------------------

## 8. Extended the correctness controls of FCIT and the Star-FCI family.

-   FCIT's own search now applies the shared I-map gate and score step
    to each committed state, for single-edge removals and for the
    saturating batch, with known separators seeded from the initial
    graph.
-   Option 3 of `fcitCorrectness` is renamed from "Saturating step" to
    **Neither**, since it imposes no gate on a commit. Whether the
    saturating pass then runs is set by `useSaturatingStep`, which is
    consulted only under option 3. Options 1 and 2 never run it.
-   When the I-map gate has no known separator for a pair, the FCIT
    algorithm now uses the pair's pruned ancestor set, which is bounded
    and deterministic. Recursive blocking, tried first before, can still
    be switched on from code.
-   Two caps on FCIT's separator sweep, `fcitSweepNfMaxSize` and
    `fcitMaxMarkFlips`, are offered in the settings. Their defaults, no
    limit and 16, keep the search that was checked exhaustively; any
    other value trades correctness for speed and is outside that check.
-   A commit listener lets a diagnostic observer see the PAG after every
    commit without changing the search.

------------------------------------------------------------------------

## 9. Added a triangles-only option to FCIT, BFCI, and the Star-FCI family.

A new `fcitTrianglesOnly` option restricts edge removal to adjacencies
that lie in a triangle of the initial graph. With an oracle, if the
starting graph is a minimal I-map of a faithful MAG without selection
bias, every spurious adjacency lies in a triangle, so skipping the rest
costs nothing. On data that premise holds only approximately, and
results can differ.

------------------------------------------------------------------------

## 10. Added a choice of how BOSS Top-K treats ties when splitting.

When BOSS Top-K splits (a `splitDelta` above zero), it sets near-tied
placements of a node aside and runs them later. A placement that ties
exactly with the one being pursued gives the same model but a different
ordering to start from. A new `splitDeferTies` parameter says whether
such ties are set aside too. The default is Yes.

In trials on simulated linear Gaussian data, at 12 and 25 variables,
deferring ties reached the best score found by any rule in 35 of 40
searches, against 27 of 40 when ties were left out. It also took several
times as many runs, and at 25 variables every search ran to its cap. With
Yes, a higher cap on the number of runs is worth considering for larger
problems.

In a later comparison at equal time, on 53 data sets of 12 to 50
variables, more random starts (`numStarts`) with no splitting reached the
best score and found the other top models more often than splitting did,
with ties set aside or not and at split deltas of 2, 10, and 50.

In 8.0.0, rounding decided which exact ties were set aside. A Top-K
search with splitting therefore takes more runs by default than it did,
and No gives the cheaper rule.

------------------------------------------------------------------------

## 11. Replaced bare errors with messages that say what is missing.

Several searches failed with a null-pointer or array-index error, or ran
on the wrong question, when an input they cannot do without was missing.
Each now stops with a message naming the algorithm, what it needs, and
where to supply it, in the interface and in code.

-   **Targets.** Restricted-BOSS, FGES-MB, PC-MB, and CStaR share one
    reading of the target names: separated by commas or spaces, with
    surrounding spaces dropped. No targets, or a name that is not a
    variable, is refused, and the message lists the offending names and
    the variables of the data.
-   **A graph to orient.** The pairwise orientation methods (Skew,
    Skew-E, RSkew, RSkew-E, R1, R2, R3, Tanh, FASK-PW) say that a Graph
    box must be connected.
-   **Clusters.** The two MIMBUILD searches say that a Latent Clusters
    box must be connected, and say so separately when the clusters were
    made for a different data set.
-   **The wrong kind of data.** The Search box's message "The algorithm
    was not expecting that type of data" is replaced by one that names
    the data set and its kind, and says whether it is the algorithm, the
    test, or the score that takes another kind. The same check is now
    made when several data sets are searched together.

------------------------------------------------------------------------

## 12. Improved the Data Audit's removal dialog.

When the audit finds that one variable is determined by others, the
removal dialog now lists every variable named in the finding. The
suggested removal is checked; the others (a determiner, the first column
of a duplicate pair, the continuous variable of a near-coarsening) appear
as unchecked alternatives that can be dropped instead. The table shows
each variable's role and can be sorted.

------------------------------------------------------------------------

## 13. Improved the Fruchterman-Reingold layout for graphs with indicators.

Attraction and repulsion in the Fruchterman-Reingold layout now act on
the clearance between two nodes' drawn boxes, not on the distance
between their centers. The natural edge length is therefore a gap
between boxes, and a short value no longer collapses a cluster into a
pile that the overlap pass then scatters. Indicators stay grouped with
their latents.

------------------------------------------------------------------------

## 14. Made the models kept by BOSS Top-K available to code.

BOSS Top-K returned its best graph and printed the other models it kept
to the console, where code that called it could not reach them. The
algorithm now offers them after a search, best first, as graphs, scores,
and variable orders. With bootstrapping there are none to give, since
the search is run on each resample.

The algorithm also says how many runs the search made and whether its
cap on runs, `maxRuns`, cut it short, that is, whether a placement that
had been set aside was left unsearched. The console output says so too.
Before, a search that reached its cap gave its models with nothing to
show that they were the best of only part of what there was.

In py-tetrad, `TetradSearch` has a new `run_boss_topk`, in Python and in
the R class under `pytetrad/R`. The best graph is the result, as for any
other search, and `get_topk_graphs()`, `get_topk_scores()`, and
`get_topk_orders()` give the models kept. `get_topk_num_runs()` and
`get_topk_stopped_by_max_runs()` give the number of runs and whether the
cap cut the search short.

------------------------------------------------------------------------

## 15. Added notes on boxes and a note for the session.

A note saying what a box is for can now be written on the box itself.
Right-click the box and choose **Note...**, or press the **Add Note...**
button in the box's window. A box that has a note shows a small yellow
mark on its colored band, and resting the pointer on the box shows the
note. The note belongs to the box and not to its contents, so it stays
when the contents are destroyed, and goes with the box when the box is
cloned or copied.

A session has a note of its own, for what cannot be said of any one box.
It is opened with **File \> Session Note...**, with the **Session Note**
button at the foot of the box palette, or by right-clicking an empty part
of the workbench.

Both kinds of note are written into a session description, come back when
a description is loaded, and appear as comments in a py-tetrad script.

The **Note** button has been taken off the box palette, since a Note box
was not attached to the box it was about. Sessions saved with Note boxes
still load, and those boxes can still be read and changed. Notes add no
field to the saved-session format, so sessions saved by earlier versions
load as before.

------------------------------------------------------------------------

## 16. Added BOSS-MD, a latent-variable search that uses a score and no tests.

**BOSS-MD**, short for BOSS-MAG Descent, has been added to the search
interface. It runs BOSS and takes the resulting DAG, which is a legal
MAG. It then repeatedly tries to delete one edge, accepting a deletion
only if a MAG score goes up and the graph stays a legal MAG. Before a
deletion it may first move to another MAG in the same Markov equivalence
class, by at most `magDescentMaxMarkChanges` changes (default 2) of the
kind that Zhang and Spirtes (2005) show keep the class. The result is
the PAG of the final MAG. The aim is to replace the testing steps of the
hybrid searches (GFCI, BFCI, FCIT), which can undo good work done by
BOSS, with scoring steps.

It takes a score from the score chooser and no test, so it runs on
continuous, discrete, and mixed data and on a covariance matrix. BOSS
runs on the score chosen, and the MAG score is the imset score built
from that same score (Andrews, Cooper, Richardson, and Spirtes 2022).
The exact Gaussian MAG BIC is kept as an option with SEM BIC,
`magDescentExactScore`, off by default. Background knowledge is
supported, the tiered reading of item 18 included. Given a graph in
place of data, the search runs from an m-separation oracle.

What is established and what is not. In the large-sample limit a
deletion is accepted only if the graph still contains the true
distribution, so true adjacencies are not removed. The search is not
known to reach the true equivalence class, and can stop with extra
adjacencies left. Under an oracle, and run without its limits on the
changes it may try, it returns the true PAG if no such stopping point
lies beneath the graph BOSS returns; that condition is an assumption,
not a result. True edges that BOSS missed are not restored. In a first
small comparison on data it did about as well as BFCI and no better than
FCIT.

BOSS-MD is marked **experimental**. In interim builds it was listed as
BOSS-MAG Descent; choices saved under that name still work. GMAS, an
earlier search of the same kind, is deprecated and no longer listed in
the interface. Sessions that used it still load.

------------------------------------------------------------------------

## 17. Added FCIT-MC, FCIT with a Markov-check gate.

**FCIT-MC** removes an edge only if the graph after the removal still
does well on the Markov checker's statistics, compared with a threshold
(`markovCheckGateThreshold`, default 0.05) and with the graph before the
removal. If the starting graph passes the Markov check, the result does
too. If the starting graph fails, the search cannot repair it and says
so in the log; a smaller penalty discount usually helps.

`markovCheckGateConditioningSetType` chooses which implied
independencies the gate tests: 1 for the Ordered Local Markov Property,
which is the default, or 2 for Recursive Blocking. These are the Markov
checker's conditioning set types of the same names. A result is
guaranteed to pass only for the type the gate used, so check it in the
Markov checker with the same type.

A pass is weaker evidence here than for a graph chosen another way,
since the search selects on the same statistics from the same data.
Under an m-separation oracle with a BOSS start, FCIT-MC returned the
true PAG on 100 of 100 random DAGs of 12 variables, 3 of them latent;
that is checked, not proved. FCIT-MC is marked **experimental**.

------------------------------------------------------------------------

## 18. Added tiered background knowledge as an option in searches for a PAG.

By default, tiers say that a variable in a later tier does not cause one
in an earlier tier. A search for a PAG then puts an arrowhead at the
later variable, and an edge across tiers can still come out as `a o-> b`
or `a <-> b`. Andrews, Spirtes, and Cooper (2020) define tiered
background knowledge more strongly: an earlier variable is a cause of
any later variable it is adjacent to, so every edge across tiers is
`a --> b`.

A new parameter, `tieredBackgroundKnowledge`, off by default, selects
that reading in FCI, FCI-Max, CFCI, RFCI, GFCI, GRaSP-FCI, SP-FCI, BFCI,
FCIT, FCIT-ZM, FCIT-SL, FCIT-MC, LV-Heuristic, and BOSS-MD. The
knowledge must then be of the paper's kind: every variable in a tier, at
least two tiers, and nothing else, so no forbidden or required edges.
Otherwise the search stops and lists the reasons.

The paper's procedure runs FCI once for each tier; Tetrad applies the
reading in a single run. Under an independence oracle the single run
gave the paper's own answers for its Figures 3 and 7, and the same PAG
as the paper's procedure on 500 of 500 random models. That the two agree
in general is argued, not proved. On simulated data where the assumption
held, the option turned about 200 circles into tails, right about 96 to
98 times in 100, and left the adjacencies as they were. Where the
assumption failed, wrong tails went from 6 to 30 for BFCI and from 6 to
35 for FCIT.

Use the option only if an earlier variable that is adjacent to a later
one is a cause of it. A directed edge does not rule out a latent common
cause in addition. The paper assumes no selection bias. For data ordered
in time, it applies when latent confounding is within a time and not
across times.

In py-tetrad, `TetradSearch` takes `tiered_background_knowledge=True` on
each of its searches for a PAG, and
`check_tiered_background_knowledge()` lists what in the knowledge is in
the way. Code that builds a search class directly can call
`knowledge.asTieredBackgroundKnowledge(names)` and give the search the
copy it returns.

------------------------------------------------------------------------

## 19. Added a per-edge penalty to DG-BIC and BF-BIC, and a one-equation option to BF-LRT.

BIC charges its penalty for each parameter. An edge between two discrete
variables of several categories has many parameters, so the score asks
far more evidence for it than for an edge between continuous variables,
and misses such edges more often; the graph then tends to fail a Markov
check. With the new `penaltyPerEdge` option, DG-BIC and BF-BIC charge
the penalty for each edge instead, at the level of evidence the penalty
discount implies for an edge between two continuous variables. For
DG-BIC, data with no discrete variable give the same result either way.
The option is off by default and is not part of the published scores.

BF-LRT and BF-BIC as published treat every basis column of a variable as
a response. The mean of a higher-order column given two or more other
variables is not a sum of functions of them one at a time. So BF-LRT
rejected true independencies, in 83 percent of tests at level 0.05 on
linear Gaussian data with two common causes, and BF-BIC added edges
between variables that share parents. BF-BIC already had an option for
this, `doOneEquationOnly`, under which only the raw variable is a
response. BF-LRT now reads the same option. With it on, true CPDAGs of
linear Gaussian data failed the Markov checker 3 times in 40, where they
failed 6 times in 40 with Fisher Z. On nonlinear data the one-equation
test is much better than the published one but is not exact.

`doOneEquationOnly` is off by default, which gives the score and test as
published. With it on, BF-BIC is not score-equivalent, so BOSS or GRaSP
is to be preferred to FGES. For BF-BIC the per-edge penalty helped only
together with the one-equation option.

In py-tetrad, `use_degenerate_gaussian_score` and
`use_basis_function_bic` take `penalty_per_edge`, and
`do_one_equation_only` on `use_basis_function_lrt` now reaches the test.

------------------------------------------------------------------------

## 20. Added an endpointwise ensemble for bootstrap results.

The **Ensemble Display** menu of a graph from a bootstrap search has a
new choice, **Endpointwise**, which votes on each endpoint mark
separately. An edge is kept if it is present in at least the edge
threshold's fraction of the resamples, 0.5 by default. An arrowhead or
tail is kept if it sits at that endpoint in at least the mark
threshold's fraction of all the resamples, 0.9 by default. Any other
endpoint of a kept edge is shown as a circle, meaning not settled by the
resamples. The other choices vote on the whole edge type, so an edge
whose two marks are each stable but whose joint type is split is
dropped, or shown with an unstable mark.

The result is a summary for reading, mark by mark. It is generally not a
legal graph of the search's type. In ten FCIT searches with 50 resamples
at the default penalty discount, the arrowheads that were right went
from 96 of 108 in the plain result to 53 of 53 at sample size 1000, and
from 120 of 137 to 97 of 100 at 5000. Tails improved but were not made
reliable. That is one simulation design.

------------------------------------------------------------------------

## 21. Added background knowledge to Causal Unmix.

The Causal Unmix box now takes a Knowledge box as a second parent. For
each variable, Causal Unmix picks by correlation the variables it will
regress on before it looks for components. With knowledge, a variable
that the knowledge forbids as a parent of the target, by tiers or by a
forbidden edge, is not a candidate, and a required parent is always
included. The knowledge plays no other part. A session description
records it.

------------------------------------------------------------------------

## 22. Made the Stats List box choose what to compare to.

When a comparison is first opened, the Stats List box now chooses
"Compare to Truth", "Compare to CPDAG", or "Compare to PAG" from the
kinds of edges in the estimated graph. The choice can still be changed
from the menu. Two limits: a DAG search whose result happens to have
every edge compelled is compared to the CPDAG, and the
Misclassifications and Edgewise Comparison boxes still need the choice
made by hand.

------------------------------------------------------------------------

## 23. Renamed the statistics for PAG and MAG searches to one scheme.

The statistics for assessing a search for a PAG or MAG, 85 of them, now
follow one pattern, Subject-Property-Measure in plain words: for example
`Bidir-LatentTrek-N` for the number of bidirected edges with a
latent-source trek in the true DAG, and `Arrow-Prec-DAG` for arrowhead
precision against the true DAG. A name has no spaces, arrows, or
brackets, so it is safe as a column name.

Every description names the kind of graph it is about, so the statistics
can be found in the Stats List chooser by typing "PAG" or "MAG". Where a
statistic has a known value for a correct PAG, its description says so.
Statistics that compute the same number share a name. Choices saved
under the old names still load. Several of these statistics were also
corrected; see item 41 under Bug Fixes.

------------------------------------------------------------------------

# Bug fixes and technical improvements

1.  Stopped the BOSS, BOSS Top-K, and CD-NOD BOSS-score wrappers from
    setting the number of threads to 4 on every run. Since February 2024
    whatever the user set was ignored, and the parameter read 4
    afterward. The registered default of 1 now applies, so BOSS runs on
    one thread unless told otherwise.

2.  Fixed the multi-threaded move in BOSS and BOSS Top-K, which put a
    node one place short of the position found to be best whenever that
    position was to its right. The defect entered on March 9, 2026, and
    is in 8.0.0. Together with item 1 it affected every BOSS run. In
    tests on shuffled columns, one and four threads gave the same graph
    in 8 of 12 searches at 20 variables, 4 of 12 at 50, and 1 of 12 at
    100; they now agree in all 36, with equal scores. The search still
    ended at a local optimum, since the test for "no better position"
    was right, and it has not been shown that the graphs were worse on
    average. But BOSS results from this release will differ from those
    of 8.0.0.

3.  Made BOSS Top-K with splitting give the same models whatever the
    number of threads. Three things differed between the two move
    methods: the order in which each added up a placement's total, so
    that totals differed in the last bit and exact ties were split by
    rounding; a second "stay where it is" placement that only the
    one-thread method set aside; and, with required edges, placements
    ruled out by knowledge. The list of models kept, which had differed
    in 6 of 10 searches at 12 variables and 10 of 10 at 25, now agrees
    in all.

4.  Fixed the repair of a starting order with respect to required edges
    in BOSS, BOSS Top-K, GRaSP, and SP. The repair made one pass, which
    is not always enough when required edges form a chain whose implied
    edges are not listed (C before A and A before B, without C before
    B). The search could then start from an order that broke a required
    edge and never put it right, and the edge could be absent from the
    result: in 18 of 60 searches for BOSS and GRaSP with a chain of four
    on ten variables. An order the one pass already left sound is not
    touched, so searches that were right before give the same result as
    before. SP, whose repair was a sort, may now report a different one
    of several equally scoring models.

5.  Fixed FCI's possible-D-SEP step. It now tests subsets of
    Possible-D-Sep(x) \ {y} in increasing size, not the whole set only,
    so that common descendants that open collider paths no longer block
    a removal. Possible-D-Sep itself follows the published definition: a
    node is included if there is a path to it on which every interior
    node is a collider or lies in a triangle. The orientation rules now
    always run, including when the possible-D-SEP step is turned off.

6.  Replaced the m-connection search with a linear-time algorithm, used
    whenever the graph has no underline triples. The same rule now
    applies to DAGs, CPDAGs, MAGs, and PAGs. This also fixes a case in
    CPDAGs where an undirected edge following an arrowhead was read as
    open.

7.  Made an FCIT search stop when asked. The stop request is checked in
    every sequential phase and polled from the worker threads during
    parallel lookahead, and is no longer turned into a legality verdict
    that let the search carry on.

8.  Made the registered default of every parameter the value that is
    used. Where code read a parameter with a default of its own that
    differed from the registered one, a parameter left alone meant
    different things from the interface, from py-tetrad, and in the
    manual. Sixty-six such reads in 33 files now take the registered
    default, and a test fails the build if one is added. Changes a
    direct caller may notice: `alpha` for CD-NOD, PCMCI, and the Python
    GIN test is 0.01, not 0.05; CAM's penalty discount, number of
    starts, and ridge are 2.0, 1, and 1e-8; the general additive model
    simulation randomizes columns and uses an input scale of 5.0. In the
    interface, new Regression and Logistic Regression boxes start at an
    alpha of 0.01, not 0.001. Saved sessions keep the values stored in
    them.

9.  Fixed `instanceRow` in the instance-specific searches and scores
    (IS-FGES, IS-GFCI, IS-BDeu, instance-augmented SEM BIC), which is
    documented as counting from 1 but was used as counting from 0. From
    the interface the default therefore meant the second row, and the
    first could not be asked for. It now counts from 1.

10. Corrected two registered defaults with which a graph could not be
    made: `mimNumChildrenPerGroup` (was 0, now 3, with a lower bound of
    1) and `mimNumStructuralNodes` (was 3 beside 5 structural edges, now
    5). With the old values the single-factor and two-factor
    measurement-model graphs failed.

11. Corrected the registered range for the error covariance of a
    bidirected edge, `covLow` and `covHigh`, from 0 and 0 to 0.1 and
    0.2. A new SEM IM made in the interface on a graph with a bidirected
    edge had an error covariance of exactly zero unless the range was
    raised.

12. Fixed PCMCI at a depth of -1, which is documented as no limit but
    skipped the condition-selection step. It now runs that step with no
    limit, and gives what a large depth gives. The interface was already
    passing -1, so PCMCI results from the interface at the default depth
    will differ. A direct caller who sets no depth now gets no limit,
    where it was a limit of 3.

13. Connected the Scale Free tab of the random graph dialog to the graph
    maker. The tab kept its values where the graph maker did not look,
    so nothing set in it had any effect. Its values now reach the
    graphs, which also means that scale-free graphs made with nothing
    changed are about twice as dense as before. The two deltas are real
    numbers and may be 0. Alpha and beta are kept strictly between 0 and
    1, and the tab warns while their sum leaves nothing for gamma.

14. Fixed the Bayes parametric model box. The choice of a range of
    category counts now applies whichever kind of box is the parent;
    with nothing set, every kind of parent gives three categories per
    variable (a Graph box used to give two to four); and the "copy"
    choice with nothing to copy from uses the range, where it used to
    leave the box with no model.

15. Fixed the reading of target names. Restricted-BOSS silently dropped
    a name it did not recognize, so that a misspelled target, or the
    second name in "X1, X2", left the search with fewer targets. PC-MB
    returned an empty graph when given only spaces. Both are now
    refused. "X1, X2" now names two targets in all four target-taking
    searches.

16. Fixed FASK-PW, which kept the first graph it was given and went on
    orienting it after being given another. It also described itself as
    RSkew.

17. Brought what each algorithm says about its data into line with what
    it does. FASK was offered for mixed data, and handles it, but the
    Search box refused to run it there; it now runs with a score for
    mixed data. PAG-Sampling-RFCI and Two-Step were offered for kinds of
    data they refuse, and no longer are. The MIMBUILD searches declare
    continuous data. FASK-Pool and FASK-Vote report the data kind of
    their score, and say how to proceed on mixed data: set the adjacency
    search to IMaGES and choose a score for mixed data.

18. Fixed the discrete and mixed loaders of `SimpleDataLoader`, which
    read the column names before the comment marker was set and never
    set the quote character for them. A file beginning with a comment
    line loaded as a single column named after the comment, with no
    error, and quoted column names kept their quotes. The Load Data
    dialog was not affected; code and py-tetrad scripts that call these
    two loaders directly were.

19. Hardened the SEM XML reader and writer: the graph may be cyclic or
    have correlated errors, error covariances are read as bidirected
    edges, fixed parameters are respected, intercepts are applied after
    coefficients, each error variance is written once, and the current
    covariance value is written, not the starting value. The file format
    is unchanged. A file saved by an earlier version still loads, but its
    error covariances read 1.0, since the true values were never written.

20. Fixed dragging of nodes in the graph workbench, where a plain click
    could snap a node to the grid, and the placement of session nodes
    when the workbench is zoomed.

21. Renamed the statistic that counts estimated bidirected edges whose
    endpoints share a direct latent common parent in the true DAG, from
    "\<-\> Correct" to `Bidir-LatentParent-N`, since it does not count
    bidirected edges of the true PAG. The name follows the scheme of
    item 23 under New Features. Sessions saved with either of the older
    abbreviations still select it.

22. The search class behind PC-MB, called directly, refuses an empty or
    null target with a message. The check in the multi-threaded BOSS
    move for a node required to precede the one being moved now looks at
    the right node; with a sound starting order (item 4) that check is
    not exercised.

23. Fixed a table rendering error for a matrix with no rows, and
    duplicate identifiers in the parameter definitions of the bundled
    manual. Removed an unused Jackson dependency from the data reader
    and the unused MyST copy of the manual.

24. Added tests that guard the above: that every selectable algorithm,
    test, and score has a manual entry; that no parameter is read with a
    default other than its registered one; that BOSS and BOSS Top-K give
    the same result at one and four threads, with and without knowledge
    and splitting; that required edges are in the result; and that no
    algorithm is offered for a kind of data it does not take. Two tests
    that depended on the state of the shared random generator now set
    their own seeds.

25. Added study harnesses for the FCIT and RLCD work: the effect of the
    saturating step and of the sweep caps under an oracle, an oracle
    search over single-edge deletions with an audit of FCIT's commits,
    whether RLCD places edges between indicators of one latent, and a
    harness that produces the manual's screenshots.

26. Fixed BOSS Top-K with BES turned on. It ran BES on the graph of
    whichever order was last scored, not on the graph its run had
    arrived at, and then rearranged the order to fit that graph. With
    three starts on 25 variables, turning BES on lowered the score of
    the result in 14 of 30 data sets. With one start, BOSS Top-K with
    BES now gives what BOSS with BES gives. BOSS itself was not
    affected. BOSS Top-K results with BES on will differ from 8.0.0.

27. Fixed the grid search editor's list of Markov checker tests, which
    showed the test last chosen on the machine, in any box, and not the
    test the box was using. A box whose checker used Fisher Z could show
    another test. It now shows the box's own.

28. Fixed `get_adjustment_sets` in py-tetrad's `TetradSearch`. Called as
    its example called it, with the source, the target, and then the
    graph type, it gave the adjustment sets for the effect of the target
    on the source. Called as its signature read, it failed. It now takes
    them in that order and gives the sets for the effect of the source on
    the target. Results got from it before should be redone. The same
    method in the R class under `pytetrad/R`, which had stopped working,
    now takes the graph type too, and that class's `markov_check` runs
    again.

29. Made the conditioning sets of the grid search box's Markov checker a
    choice. Since December 2025 the box used one type whatever was
    stored, and its editor had no control for it. The comparison
    settings now have a **Markov Checker Conditioning Sets** list, the
    choice is saved with the box, and a session description records it
    when it is not the default. The default is unchanged: the ordered
    local Markov property with sink elimination.

30. Added scores and tests for discrete and mixed data to the R class
    under `pytetrad/R`, which offered only SEM BIC and Fisher Z: BDeu,
    Chi Square, and G Square for discrete data, and the Conditional
    Gaussian and Degenerate Gaussian scores and tests for mixed data.
    Its `get_adjustment_sets` gained the Henckel pruning and O-set
    options the Python one has. Also fixed `stable_fas` in that class's
    `run_pc` and `run_fci`, which was set under a name Tetrad does not
    have, so that asking for the unstable adjacency search had no
    effect.

31. Fixed GFCI, GRaSP-FCI, SP-FCI, BFCI, FCIT-ZM, and FCIT-SL, which
    could remove a required edge. Their edge-removal step did not skip
    required adjacencies, so a required edge between two variables that
    the data tested as independent was taken out. In a test over eleven
    search configurations on random models with latent variables, 120 of
    264 required edges were missing from the results; none are now. FCI,
    RFCI, and FCIT were not affected.

    A required edge is now always in the graph. In a few percent of
    random models it comes back without its orientation. When the graph
    with its knowledge marks is not a legal PAG, these searches return
    the graph without the knowledge marks, and say so in the log. That
    behavior is not new.

32. Fixed a defect in the Markov checker for graphs with bidirected
    edges. The Markov blanket of a variable could include the variable
    itself when a path of colliders led back to it. The ordered local
    Markov and Markov blanket checks then tested some independencies
    conditional on one of the two variables being tested, which always
    look dependent. Graphs with bidirected edges, correct PAGs included,
    could be reported as violating Markov when they did not. Markov
    checker results for PAGs and MAGs from earlier versions should be
    rerun.

33. Fixed the Markov checker's Stop button, and its speed for tests that
    are expensive to set up. The checker reset its test's rows before
    every fact, even when all rows were used. For BF-LRT with the EM
    missing-data policy this reran the whole EM estimate for each fact,
    which could take minutes each and could not be stopped. The checker
    now leaves the test alone unless a fraction of the sample is asked
    for, and the EM estimate stops when Stop is pressed. Opening the
    checker no longer starts extra background processes, and setting
    parameters no longer freezes the window.

    The same change corrects Fisher Z under the EM and pairwise policies
    in the Markov checker, which had in fact been run with test-wise
    deletion. Markov checker results for Fisher Z under those policies
    should be rerun.

34. Corrected the Degenerate Gaussian likelihood ratio test (DG-LRT) for
    discrete variables of three or more categories. For a test whose
    first variable was such a variable, the statistic was not the
    likelihood ratio and had too few degrees of freedom. The test gave a
    different answer when the two variables were named in the other
    order, or when a variable's categories were numbered differently,
    and its p-values were not uniform under independence, so that
    correct graphs often failed the Markov checker. The statistic is now
    the likelihood ratio of the Degenerate Gaussian score. DG-LRT
    results on data with such variables will change.

35. Fixed the Lee and Hastie simulation, which left some latent
    variables in the data. A latent variable that the simulation made
    discrete was kept as a measured column, while the true graph still
    called it latent. Simulations with latent variables from this model
    should be rerun.

36. Stopped the linear SEM simulation from changing the caller's Fisher
    Z settings. It set the shrinkage mode to Ledoit-Wolf and the
    regularization to 0.001 in the parameters it was given. Neither
    affects the simulation, but a Fisher Z test built afterwards from
    the same parameters shrank its correlations. On true CPDAGs of
    linear Gaussian data the Markov checker then failed 39 times in 40,
    against 3 with the registered defaults. Also fixed BF-BIC with the
    one-equation option for a discrete child, which was scored on the
    first of its indicator columns only.

37. Stopped BFCI, GFCI, GRaSP-FCI, SP-FCI, FCIT, and FCIT-MC from
    conditioning on variables that the tiers place later than both
    variables under test. Such a variable causes neither of the two and
    is never needed to separate them, and each further conditioning set
    tried is another chance for a test to accept an independence that is
    not there. In one test, 2,488 of the 2,952 tests BFCI made
    conditioned on a later variable.

    On simulated data with tiers, BFCI kept more true adjacencies, with
    adjacency recall going from 0.485 to 0.585 in one design, and
    adjacency precision did not change. The share of arrowheads that are
    right fell by one to three points. For FCIT at its defaults the
    change removed about a third of the tests and left 37 of 40 graphs
    as they were. Results of these searches with tiers will differ from
    8.0.0.

    Only tiers are consulted, and a variable in no tier is never
    excluded. The argument that nothing is lost assumes the tiers are
    true; it is argued, not machine-checked. FCI already had the filter.
    FCIT-ZM and FCIT-SL do not have it yet.

38. Bounded the memory used by test-wise deletion. Two caches, of rows
    and of covariances, grew without limit, so that a long search with a
    test under test-wise deletion could run out of memory. On mixed data
    of 19 variables and 32,000 rows that happened after about 2,100
    tests on a one-gigabyte heap. The same run now stays under 75
    megabytes for 24,000 tests, is about twice as fast, and gives the
    same p-values.

    A caution, now stated in the code's documentation of the Degenerate
    Gaussian score: test-wise deletion should not be used with a score
    search (BOSS, GRaSP, SP, FGES). Two parent sets of one variable are
    then scored on different rows, and false edges are added at a rate
    that does not fall with the sample size: in 29 to 50 of 100
    simulated data sets, against 0 to 8 with the pairwise covariance.
    Use the pairwise or EM covariance policy for such searches.
    Test-wise deletion remains sound for a single independence test. The
    combination is documented, not prevented.

39. Fixed the Ensemble Display menu, in which no choice other than
    Median had any effect. Since a change of October 2026 a search
    result reached the workbench without its sampling graph, and every
    other choice failed with an error that reached only the console. The
    menu works again, and is greyed out, with a tooltip, for a graph
    that has no sampling graph.

40. Fixed the PAG edge marks "definitely direct" and "possibly direct",
    which had been the wrong way round since November 2024. An edge from
    X to Y is now marked definitely direct when no other potentially
    directed path leads from X to Y. On the true PAGs of 400 random
    DAGs, every edge now marked definitely direct is direct in the DAG,
    664 of 664; before, 763 of 915 were. The thick edges in the graph
    workbench and the statistics that count these edges change
    accordingly. A graph saved as text with its marks keeps the old
    marks until it is marked up again.

41. Corrected several statistics for PAG and MAG searches, named as in
    item 23 under New Features.

    -   `PAG-Maximal` gave no value for a graph that is not maximal,
        where it should give 0, so its row disappeared from the table
        exactly when it mattered.
    -   `MAG-Legal` read 0 for every PAG with a circle endpoint.
    -   `Visible-NoLatentParent-N` and
        `Visible-Compatible-NotAncestor-N` read 0 unless another
        statistic had run first.
    -   `Compatible-N`, and the other statistics restricted to edges
        compatible with the true PAG, counted edges that the true PAG
        lacks.
    -   `Bidir-LatentTrek-N` now counts only treks whose source is
        latent. The weaker count, a latent common ancestor of any kind,
        is kept as `Bidir-LatentAncestor-N`.
    -   Three statistics that need a true graph were offered for
        empirical data, and three that do not need one failed without
        it.

42. Made BOSS Top-K take its random starts as BOSS does. Each start of
    Top-K now begins from the order the last one ended at, as in BOSS.
    With several starts and no splitting the two had differed for this
    reason alone.

43. Made dialogs open on the monitor the Tetrad window is on. With
    Tetrad on an external monitor, a dialog with no parent window came
    up on the primary screen. Fifteen such dialogs now name their
    parent, and any other dialog that opens on a different monitor from
    the window it belongs to is moved over that window.

    Also fixed a failure to start. On a machine where no session had
    ever been saved or loaded, Tetrad stopped with an error before its
    window appeared. This affected 8.0.0.

44. Fixed the slow display of a large result of a latent-variable
    search. The edge marks of a PAG were computed on the workbench's own
    graph, which put a copy of the whole graph on the Undo stack eight
    times for each directed edge, every time the box was opened.
    Reopening a Search box on a PAG of 545 nodes and 1,256 edges took 27
    seconds and now takes 1. The search itself was never run again.

    Sped up the Richards layout for large graphs, and stopped the
    workbench laying out a new graph twice. Layouts of graphs above
    roughly 300 nodes and 600 edges can differ from before, since the
    work spent on reducing edge crossings now has a limit.

45. Removed superseded latent-variable search classes, and renamed two.
    Twenty search classes that were earlier or experimental versions of
    BFCI, GFCI, GRaSP-FCI, SP-FCI, FCIT, FCIT-ZM, and FCIT-SL, and that
    no algorithm in the interface used, have been removed from
    `edu.cmu.tetrad.search`: `StarFciOriginal`, `StarFciGuaranteePag`,
    `StarFciKeepKnowledgeOrientations`, `StarFciB`, `StarFciC`,
    `StarFciD`, `BfciC`, `BfciD`, `BfciBryan`, `BfciBryanScore`,
    `BfciScoreCheck`, `FcitKeepKnowledgeOrientations`, `FcitMarkov`,
    `FcitMagMarkov`, `Fcit2`, `FcitZm2`, `FcitSl2`, `FcitSlScoreCheck`,
    and the classes that were named `FcitZm` and `FcitSl` in 8.0.0.

    The classes that FCIT-ZM and FCIT-SL run,
    `FcitZmKeepKnowledgeOrientations` and
    `FcitSlKeepKnowledgeOrientations`, are now named `FcitZm` and
    `FcitSl`. Code that used the long names should use the short ones.
    Code that called `FcitZm` or `FcitSl` directly needs no change and
    now gets the current class, which keeps background knowledge. The
    algorithms listed in the interface are unchanged, and saved sessions
    still load.

46. Fixed py-tetrad's `TetradSearch`, which could not be imported on an
    installation without the `networkx` package. An unused import of it
    had been in the module since October 2026, and `networkx` is not
    among py-tetrad's requirements. Also, `use_basis_function_lrt` no
    longer warns that `do_one_equation_only` is ignored, which stopped
    being true with item 19 under New Features.

47. Corrected the spelling of "Random Forward DAG" in the interface, and
    spelled out FFML as Fourier-Feature Marginal Likelihood.

48. Added tests that guard the above: that required edges are in the
    result of every search for a PAG; that BFCI and FCIT make no test on
    a later tier; that the Markov blanket of a variable leaves the
    variable out; that the Markov checker stops when asked and keeps a
    test's rows; that the edge marks of a PAG are computed without
    changing the graph; that the renamed statistics are found under
    their old names; and that a session saved before BOSS-MD took a
    score still loads.

49. Added study harnesses for the work above: the precision of
    latent-variable searches from sample, FCIT-MC against FCIT, the
    Markov checker with DG-LRT and with BF-LRT on simulated mixed and
    nonlinear data, Causal Unmix with knowledge, and, for BOSS-MD, the
    stopping points under an oracle and the agreement of the imset score
    with the exact MAG score.