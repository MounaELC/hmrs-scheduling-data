# HMRS scheduling instances and results

Instances and computational results for the paper

M. Elouchdi, F. Belkaid, N. Brahimi. *Joint return selection, worker and vehicle scheduling in hybrid manufacturing-remanufacturing systems: Exact fleet feasibility via shifted cumulative constraints.*

Instance names follow the paper. H08-L3-05 has 8 jobs, layout 3 and dataset 5.

## Instances

`instances/reference/` contains the 200 instances of the method comparison (N = 4, 8, 12, 16 and 20 jobs, layouts 1 to 4, datasets 1 to 10) and the four-job instances of datasets 11 to 27, which are used only for the Pareto fronts.

The other folders contain the same instances with one setting changed (Sections 5.1, 5.4 and 5.5 of the paper):

- `expanded_qualifications/`: the added qualifications of Table 2
- `longer_cleaning/`: the cleaning and inspection times of class II and class III returns are multiplied by 5/4 and 3/2, respectively, and rounded to a multiple of 10
- `worse_condition/`: condition classes I, II and III drawn with probabilities 1/4, 3/8 and 3/8 instead of 1/2, 1/4 and 1/4
- `worse_condition_expanded/`: worse condition and expanded qualifications
- `reallocated_hours/`: W1 and W2 are available for 440N time units, W3 and W4 for 360N
- `one_vehicle/`: one AGV instead of two
- `halved_travel/`: all travel times halved
- `delayed_new_components/`: new key components become available at LU at time ρ (given in the file name) instead of time 0

`instances/instances.csv` lists every file with its number of jobs, layout, dataset, number of returns and the experiments that use it. Configurations O02, O04 and O10 to O13 of the supplementary material use the same files as O01 and O03, with sequential source selection or another recovery target or workload ceiling.

### File format

Each instance is a JSON file. All times are integers, in the same time units as the results of the paper.

```
name                    instance name
setting                 folder name above
layout                  BU layout (1 to 4)
vehicles                number of AGVs, K
recovery_target         minimum number of requirements supplied from returns, RC (N/2)
workload_ceiling        WL
horizon                 scheduling horizon H
new_component_release   earliest start of the movement of a new key component
zones                   transport zone of each station (LU is zone 0)
travel_times            travel time from zone (row) to zone (column), zones 0 to 4
workers                 availability window [r_w, d_w] of W1 to W4; A_w = d_w - r_w
jobs                    id, specification of the key component, operations
returns                 id, specification, condition class, recovery operations
```

Stations: D disassembly, C cleaning, P part inspection, SR1 and SR2 specialist reprocessing, F1 and F2 finishing, Q testing, A1 to A3 assembly, LU load/unload. An operation is written `[station, {worker: processing time}]` and lists the qualified workers only.

The movements and precedences are not stored, since they follow from the jobs and returns:

1. A job is brought from LU to A1 before its first operation, performs A1, A2 and A3 in this order, and its product is taken from A3 back to LU.
2. The key component of a job is consumed by its A2 operation. A new component is carried from LU to A2.
3. A return can supply any job that requires its specification. If return r supplies job j, r is carried from LU to D and its operations are performed in the order given. Two consecutive operations in different zones are separated by a movement, and two in the same zone by a direct precedence. The recovered component is carried from the last station (Q) to the A2 station of job j, and the remaining parts of the return go back from D to LU once disassembly is finished.
4. The duration of a movement is the travel time between the zones of its origin and its destination. Each vehicle starts at LU and need not return there, and empty and loaded trips take the same time.
5. The exit time ET is the completion time of the last movement to LU of a product or of the remaining parts of a return. The relative workload of a worker is its total processing time divided by A_w, and Lmax is the largest relative workload.

Each return supplies at most one job, and unselected returns remain in stock.

## Results

One CSV file per experiment in `results/`. Common columns:

- `status`: OPTIMAL (lexicographic optimum proved), INFEASIBLE or TIME_LIMIT
- `ET`: exit time of the best schedule, `LB`: lower bound on the exit time, `gap` = 100 (ET - LB) / ET
- `Lmax`: maximum relative workload in percent
- `time`: computation time in seconds
- `sources`: source of the key component of each job, in job order (N for a new component, otherwise the return)

Files:

- `method_comparison.csv`: every run of LBBD, CP-IP, CP-A, CP-I and the MILP (Section 6.1, Supplementary Tables S4 to S8). `LB_initial` is the lower bound before the search starts.
- `best_values.csv`: best exit time and largest lower bound found on each instance by LBBD, CP-IP, CP-A and CP-I, and the methods that found them.
- `lbbd_variants.csv`: LBBD, LBBD with basic cuts and LBBD without the time-indexed LP on dataset 1, N = 4 and 8 (Section 6.2). `LP_gain` is the increase of the lower bound given by the LP.
- `operational.csv`: configurations O01 to O13 for N = 4 and 8 on layouts 1 and 4 (Section 7 and Supplementary Section S5).
- `delayed_new_components.csv`: four-job instances of datasets 1 and 2 with new key components released at ρ = kR/2 (k = 0 is the reference instance), solved with RC = 0 and RC = 2 (Supplementary Section S5).
- `pareto_fronts.csv` and `pareto_points.csv`: four-job Pareto fronts between exit time and Lmax in each setting (Sections 5.5 and 7, Supplementary Section S8). The fronts file gives the fastest and the most balanced schedule of each front, and the points file every nondominated point with the load of each worker, the total processing time and the Gini index of the relative workloads. In the setting `sequential_sources`, the sources are fixed by the sequential procedure.
- `bilge_ulusoy.csv`: the 40 job-shop configurations of Bilge and Ulusoy (1995), with the best published exit times and MILP times of Fontes et al. (2023). See Section 6.3 and Supplementary Section S7.
- `flexible_job_shop.csv`: makespan and lower bound after 600 seconds on the 54 configurations of dataset 5 of Berterottière et al. (2024), with the two tabu-search makespans they report, after 10,000 nonimproving iterations and after 600 seconds. See Section 6.3 and Supplementary Section S6.

All runs used one thread on an AMD Ryzen 7 5800H with 16 GB of memory and IBM ILOG CPLEX Optimization Studio 22.1. The time limit was 3600 seconds per instance (7200 seconds per Pareto front).

The benchmark instances of Bilge and Ulusoy (1995) and Berterottière et al. (2024) are not included here; they are available from their authors.

## Code

The code is available from the corresponding author on request.

## License

The instances and results are released under the Creative Commons Attribution 4.0 International license (see `LICENSE`). Please cite the paper if you use them.

## References

Berterottière, L., Dauzère-Pérès, S., Yugma, C. (2024). Flexible job-shop scheduling with transportation resources. European Journal of Operational Research 312, 890-909.

Bilge, Ü., Ulusoy, G. (1995). A time window approach to simultaneous scheduling of machines and material handling system in an FMS. Operations Research 43(6), 1058-1070.

Fontes, D.B.M.M., Homayouni, S.M., Gonçalves, J.F. (2023). A hybrid particle swarm optimization and simulated annealing algorithm for the job shop scheduling problem with transport resources. European Journal of Operational Research 306(3), 1140-1157.
