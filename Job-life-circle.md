1. A new job is scheduled to a template node, its state is changed to W by wm_scheduler. The scheduler does not set job.nodes=[TemplateName], but sets timetable.job_nodes=[TemplateNodeId]
2. wm_compute ignores such timetables
3. wm_relocator begins a remote partition creation if it sees job in timetable with job_nodes=[TemplateNodeId] and job is in state W. 
4. When the partition is ready, then the relocator modifies the job’s timetable in db: updates job_nodes=[new partition node ids].
5. wm_compute picks the timetable and send the job to the partition for execution.