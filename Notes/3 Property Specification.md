* Typically specifications are metrics of system performance
* Goes over first order logic, propositional logic, temporal logic
## 3.1 Properties of Systems
* _Metric_ maps system performance to real behavior of a system
* _Specification_ maps behavior to true/false
## 3.2 Metrics for Stochastic Systems
* Want to find probability distributions for metrics $f(\tau)$
### 3.2.1 Expected Value
* $\mathbb{E}_{\tau \sim p(\cdot)} \left[ f(\tau) \right] = \int f(\tau) p(\tau) d\tau$
* For binary metric it is probability of hitting the metric
### 3.2.2 Variance
* $Var_{\tau \sim p(\cdot)} \left[ f(\tau) \right] = \mathbb{E}\left[ f(\tau) - \mathbb{E}_{\tau \sim p(\cdot)} \left[ f(\tau) \right] \right]$
### 3.2.3 Value at Risk
* Function $f(\tau)$ which maps outcome to damage
	* _Value at Risk_ (VaR) is highest value not to be exceeded with probability $\alpha$
### 3.2.4 Conditional Value at Risk
* Expected value of the metric $f(\tau)$ given that we exceed the VaR
	* Higher value means that system performance is worse under worst case scenarios
### 3.3 Composite Metrics
* Can create a _pareto frontier_ of system performance
### 3.3.1 Weighted Metrics
* Traverses the pareto frontier
### 3.3.2 Goal Distance Metrics
* Can also calculate $L_p$ norm between pareto front location and _utopia point_ which is unachievable
* Can also weight individual elements of $L_p$ sum
### 3.3.3 Preference Elicitation
* Hard for experts to give explicit weights, so just ask them to look at systems and choose between them
	* Bisecting is most efficient, choose bisections to maximally reduce weight space
## 3.4 Logical Specifications
* Can explicitly state requirements as _logical specifications_ $\psi$
### 3.4.1 Propositional Logic
* _Propositional logic_ connects propositions using logical operators
	* Simplest are negation ($\lnot$) and _conjunction_ ($\land$)
	* _disjunction_ ($\lor$), _implication_ ($\rightarrow$), and biconditional ($\leftrightarrow$)
### 3.4.2 First-Order Logic
* Represents objects with _variables_
* _Predicate functions_ operate on variables and return true or false
* _Quantifiers_ limit or expand scope of variables (ex. $\exists$ for "there exists" and $\forall$ for "for all")
## 3.5 Temporal Logic
* Gives example of trajectory with state variables $x$ and enforcing both that the trajectory loci does not contain obstacles and includes the end goal
### 3.5.1 Linear Temporal Logic
* Considers events over time
* Always ($\Box P$) means that the proposition is always true
* Eventually ($\Diamond P$) means that at some point the proposition will be true
* Until operator $P \ \mathcal{U} \ U$ requires that P be true at least until Q becomes true
### 3.5.2 Signal Temporal Logic
* _Signal_ is real valued function in discrete time
* Added functions
	* Restricting LTL operations to intervals ex. $\Box_{[a, b]} P$ means that P must be true over the interval a to b
	* Predicate $\mu_c (s_t)$ which is true if $\mu(s_t) > c$
* Can calculate robustness (ex. $\rho (s_t, \mu_c) = \mu (s_t) - c$)
* <mark>TODO page 81</mark>
## 3.6 Reachability Specifications
* Let $R(s_t)$ be true if $s_t \in S_T$ for target states $S_T$
* $\psi = \Diamond R (s_t)$ means that eventually the trajectory states reaches the target state set, while $\psi = \lnot \Diamond R(s_t)$ means that we stay out of a set of states to avoid
* Solving LTL problems
	* First convert to Buchi automation
		* Buchi automation consists of set of states $\mathcal{Q}$, initial state $q_1 \in \mathcal{Q}$, propositions $\Pi$, transition function $\delta$, and a set of accepting states.
		* Transition function $\delta$ maps state and atomic propositions to next state
			* Deterministic if there is exactly one state for each state and atomic proposition
		* Accepting states are terminal states where the state loops back into itself for infinite evaluations
		* <mark>TODO page 86</mark>
## 3.7 Summary
* Metrics and specifications allow us to quantify the desired behavior of a system
* Stochastic systems usually have metrics that are distributions
* Composite metrics capture full system optimization
* Tour of logic which includes reachability