
### What my program already does

- [x] Sends a thread x philo (argv[1])

- [X] Mutex protects forks, and terminal

- [x] Clears, exits and destroys mutex correctly

- [X] Program stops when either all finished eating or when a philosopher dies
      
- [x] Program inmediatly stops and doesnt have more than 10ms between death and printing

- [x] ONE PHILO CASE

     *-> I must repair the philo program so it doesnt get stuck trying to get a fork that doesnt exist*

- [x] Check that with nb of times each philo must eat parameter the program works correctly

     *-> looks like they eat for longer time while waiting for another philosopher to finish but just the last time before they finish*
     *-> one philo eats nb_times + 1 until program realizes it must end*

- [x] Cheak this cases

     ``1 800 200 200``   -> dies

     ``5 800 200 200 ``  -> lives

     ``5 800 200 200 7`` -> lives and stops after they eat 7 times each   

     ``4 410 200 200``   -> lives (not every ex passes this, but they live till 6000 ms)

     ``4 310 200 100``   -> dies

- [x] Check leaks

- [x] Check how the death of a philosopher is verified (check_death) and if there is a mutex (mutex_lockmeal) to prevent a philosopher from dying and starting eating at the same time.

- [x] LazyTester OK

- [x] No Data Traces

- [x] Norminette

### To do

- [ ] More extreme cases (OPTIONAL)

     ``3 310 103 103``    -> lives (not every ex passes this)
 
     ``3 310 104 104``    -> dies 

- [ ] Cases that must pass (OPTIONAL)

     `` 3 310 100 100``   -> lives 


