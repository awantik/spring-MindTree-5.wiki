URL for getting started https://spring.io/guides/gs/scheduling-tasks/

@EnableScheduling - This will enable scheduler with the application
@Component - Class containing scheduled tasks, whose bean will be created


###@Scheduled
The function that is scheduled
* Annotation Options
  - fixedRate : The task is scheduled after fixed amount of time from the start of previous task
  - fixedDelay : The task is scheduled after fixed amount of time from the end of previous task

