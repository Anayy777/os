-------------->>>>getpid<<<<<<<<---------------------


#include <stdio.h>
#include <unistd.h>

int main() {
    pid_t pid=getpid();  // Process ID
    printf("process ID (PID): %d\n", pid);
    return 0;
}

OUTPUT:$ gcc -o q3 q3.c
$ ./q3

-------------->>>>fork<<<<<<<<---------------------

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main() {
    pid_t pid;  // Process ID

    // Create a new child process using fork()
    pid = fork();

    if (pid < 0) {
        // Fork failed
        perror("Fork failed");
        exit(1);
    } else if (pid == 0) {
        // Child process: Execute the Linux command
        printf("Child Process: Executing 'ls -l'\n");
        execlp("ls", "ls", "-l", (char *)NULL);

        // If execlp returns, it must have failed
        perror("execlp failed");
        exit(1);
    } else {
        // Parent process: Wait for the child to finish
        printf("Parent Process: Waiting for child to complete\n");
        wait(NULL);
        printf("Parent Process: Child completed\n");
    }

    return 0;
}

OUTPUT:$ gcc -o q3 q3.c
$ ./q3
-------------->>>>same program, same code : same program, different code.<<<<<<<<---------------------

#include<stdio.h>
#include<stdlib.h>
#include<unistd.h>
#include<sys/wait.h>
#include<sys/types.h>
void sameprogramsamecode(){
    system("clear");
    fprintf(stdout,"Now parent and child will execute same code print pid of themselves and then exit\n");
    fprintf(stdout,"pid: %d\n", getpid());
    exit(1);
}
void sameprogramdifferentcode(){
    fprintf(stdout,"Now we will execute different code in parent and child\n");
    pid_t pid = fork();
    if(pid == 0){
        fprintf(stdout,"Inside child with pid: %d\n", getpid());
        exit(1);
    } else if(pid > 0){
        fprintf(stdout,"Inside parent with pid: %d\n", getpid());
    } else {
        fprintf(stderr,"ERROR: while forking");
    }
}
void sameprogramwaitforchildtoexit(){
    fprintf(stdout,"Now we will execute different code in parent and child and parent will wait for child\n");
    pid_t pid = fork();
    if(pid == 0){
        fprintf(stdout,"Inside child with pid: %d\n", getpid());
        fprintf(stdout,"Exiting child\n");
        exit(1);
    } else if(pid > 0){
        sleep(1);
        fprintf(stdout,"Inside parent with pid: %d\n", getpid());
        fprintf(stdout,"Parent waiting for child\n");
        wait(NULL);
        fprintf(stdout,"Exiting parent\n");
    } else {
        fprintf(stderr,"ERROR: while forking");
        exit(1);
    }
}
int main(){
    int choice;
    while(1){
        printf("1) Same program and same code\n");
        printf("2) Same program and different code\n");
        printf("3) Before terminating the parent wait for the child to finish its task\n");
        printf("4) Enter 0 to exit\n");
        scanf("%d", &choice);
        switch(choice){
            case 0:
                exit(0);
            case 1:
                sameprogramsamecode();
                break;
            case 2:
                sameprogramdifferentcode();
                break;
            case 3:
                sameprogramwaitforchildtoexit();
                break;
            default:
                printf("ERROR: wrong choice try again...\n");
        }
    }
    return 0;
}

OUTPUT:$ gcc -o q4 q4.c
$ ./q4
-------------->>>>kernel-vers, cpu type<<<<<<<<---------------------


﻿#include <stdio.h>
#include <stdlib.h>
int main() {
    printf("Kernel Version:\n");
    system("cat /proc/version");
    printf("\nCPU Type and Model:\n");
    system("cat /proc/cpuinfo | grep 'processor\\|model'");
    return 0;
}

OUTPUT:$ gcc -o q5 q5.c
$ ./q5
-------->>>>>>>>memory info<<<<<<<<<<----------------


﻿#include <stdio.h>
#include <stdlib.h>
int main() {
  printf("\nKernel Version:\n");
  system("cat /proc/version");
  printf("\nInformation on Configured amount of free and used memory\n");
  system("cat /proc/meminfo | awk '/Mem/ {print}'");
  return 0;
}

OUTPUT:$ gcc -o q6 q6.c
$ ./q6
--------------->>>>>>>copy using system call<<<<<<<<<--



﻿#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <fcntl.h>
#define BUFFER_SIZE 1024
void copy(char*, char*);
int main(int argc, char *argv[]) {
    if (argc != 3) {
        fprintf(stderr, "ERROR: usage: %s <src> <dst>\n", argv[0]);
        exit(1);
    }
    printf("Copying %s to %s\n", argv[1], argv[2]);
    copy(argv[1], argv[2]);
    return 0;
}
void copy(char *src, char *dst) {
    int sfd, dfd, count;
    char buffer[BUFFER_SIZE];
    mode_t fileMode = S_IRUSR | S_IWUSR | S_IRGRP | S_IROTH;
    sfd = open(src, O_RDONLY);
    if (sfd < 0) {
        fprintf(stderr, "ERROR: %s doesn't exist or cannot be opened for reading\n", src);
        exit(1);
    }
    dfd = open(dst, O_CREAT | O_WRONLY | O_TRUNC, fileMode);
    while ((count = read(sfd, buffer, BUFFER_SIZE)) > 0) {
        write(dfd, buffer, count);
    }
    close(sfd);
    close(dfd);
}

OUTPUT:$ gcc -o q7 q7.c
$ cat source_file
hello! this is the source file.
$ cat destination_file
$ ./q7 source_file destination_file
file copied successfully.
$ cat destination_file
hello! this is the source file.

-------------->>>>>>>>>>>FCFS<<<<<<<<------------------------



﻿#include <stdio.h>
struct Process {
    int pid;
    int arrival_time;
    int burst_time;
    int waiting_time;
    int turnaround_time;
};
void fcfs_scheduling(struct Process processes[], int n) {
    int total_waiting_time = 0, total_turnaround_time = 0;
    printf("Process\tArrival Time\tBurst Time\tWaiting Time\tTurnaround Time\n");
    for (int i = 0; i < n; i++) {
        printf("%d\t\t%d\t\t%d\t\t%d\t\t%d\n",
               processes[i].pid, processes[i].arrival_time, processes[i].burst_time,
               processes[i].waiting_time, processes[i].turnaround_time);
    }
    printf("Average Waiting Time: %.2f\n", (float)total_waiting_time / n);
    printf("Average Turnaround Time: %.2f\n", (float)total_turnaround_time / n);
}
int main() {
    int n;
    printf("Enter the number of processes: ");
    scanf("%d", &n);
    struct Process processes[n];
    printf("Enter arrival and burst time for the processes:\n");
    for (int i = 0; i < n; i++) {
        processes[i].pid = i + 1;
        printf("Process %d Arrival Time: ", i + 1);
        scanf("%d", &processes[i].arrival_time);
        printf("Process %d Burst Time: ", i + 1);
        scanf("%d", &processes[i].burst_time);
    }
    fcfs_scheduling(processes, n);
    return 0;
    }

OUTPUT:$ gcc -o q8 q8.c
$ ./q8    

------------->>>>>>>>>>>>>>SJF<<<<<<<<<<<<<<-------------
    
    
#include<stdio.h>
void main()
{
int bt[20],p[20],wt[20],tat[20],i,j,n,total=0,pos,temp;
float avg_wt,avg_tat;
printf("Enter number of process:");
scanf("%d",&n);
printf("\nEnter Burst Time:\n");
for(i=0;i<n;i++)
{
printf("p%d:",i+1);
scanf("%d",&bt[i]);
p[i]=i+1; //contains process number
}
//sorting burst time in ascending order using selection sort
for(i=0;i<n;i++)
{
pos=i;
for(j=i+1;j<n;j++)
{
if(bt[j]<bt[pos])
pos=j;
}
temp=bt[i];
bt[i]=bt[pos];
bt[pos]=temp;
temp=p[i];
p[i]=p[pos];
p[pos]=temp;
}
wt[0]=0; //waiting time for first process will be zero
//calculate waiting time
for(i=1;i<n;i++)
{
wt[i]=0;
for(j=0;j<i;j++)
wt[i]+=bt[j];
total+=wt[i];
}
avg_wt=(float)total/n; //average waiting time
total=0;
printf("\nProcess\t Burst Time \tWaiting Time\tTurnaround Time");
for(i=0;i<n;i++)
{
Sjf
tat[i]=bt[i]+wt[i]; //calculate turnaround time
total+=tat[i];
printf("\np%d\t\t %d\t\t %d\t\t\t%d",p[i],bt[i],wt[i],tat[i]);
}
avg_tat=(float)total/n; //average turnaround time
printf("\n\nAverage Waiting Time=%f",avg_wt);
printf("\nAverage Turnaround Time=%f\n",avg_tat);
}

OUTPUT:$ gcc -o q9 q9.c
$ ./q9

--------->>>>>>>>>>>>Non-primitive<<<<<<<<<<<-----------------


﻿#include<stdio.h>
int main()
{
int bt[20],p[20],wt[20],tat[20],pr[20],i,j,n,total=0,pos,temp;
float avg_wt,avg_tat;
printf("Enter Total Number of Process:");
scanf("%d",&n);
printf("\nEnter Burst Time and Priority\n");
for(i=0;i<n;i++)
{
printf("\nP[%d]\n",i+1);
printf("Burst Time:");
scanf("%d",&bt[i]);
printf("Priority:");
scanf("%d",&pr[i]);
p[i]=i+1; //contains process number
}
//sorting burst time, priority and process number in ascending order using selection sort
for(i=0;i<n;i++)
{
pos=i;
for(j=i+1;j<n;j++)
{
if(pr[j]<pr[pos])
pos=j;
}
temp=pr[i];
pr[i]=pr[pos];
pr[pos]=temp;
temp=bt[i];
bt[i]=bt[pos];
bt[pos]=temp;
temp=p[i];
p[i]=p[pos];
p[pos]=temp;
}
wt[0]=0; //waiting time for first process is zero
//calculate waiting time
for(i=1;i<n;i++)
{
wt[i]=0;
for(j=0;j<i;j++)
wt[i]+=bt[j];
total+=wt[i];
Write a program to implement non-preemptive priority-based
scheduling algorithm. .
}
avg_wt=(float)total/n; //average waiting time
total=0;
printf("\nProcess\t Burst Time \tWaiting Time\tTurnaround Time");
for(i=0;i<n;i++)
{
tat[i]=bt[i]+wt[i]; //calculate turnaround time
total+=tat[i];
printf("\nP[%d]\t\t %d\t\t %d\t\t\t%d",p[i],bt[i],wt[i],tat[i]);
}
avg_tat=(float)total/n; //average turnaround time
printf("\n\nAverage Waiting Time=%f",avg_wt);
printf("\nAverage Turnaround Time=%f\n",avg_tat);
return 0;
}

OUTPUT:$ gcc -o q10 q10.c
$ ./q10
---------->>>>>>>>>pthreads<<<<<<<<<<<<<<--------------


﻿#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>
int sum = 0; // Data shared among threads
void *runner(void *param) {
    int *upper = (int *)param;
    for (int i = 0; i <= *upper; i++) {
        sum += i;
    }
    pthread_exit(0);
}
int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "Usage: %s <upper_limit>\n", argv[0]);
        return -1;
    }
    int upper = atoi(argv[1]);
    pthread_t tid;
    pthread_attr_t attr;
    pthread_attr_init(&attr);
    pthread_create(&tid, &attr, runner, &upper);
    pthread_join(tid, NULL);
    printf("Sum of numbers from 1 to %d is %d\n", upper, sum);
    return 0;
}

OUTPUT:$ gcc -o q11 -pthread q11.c
$ ./q11 5
----------------->>>>>fit question<<<<<<<<<---------------


#include<stdio.h>
#include<unistd.h>
#include<stdlib.h>

// Function to enter values in array
void accept(int a[], int n) {
    int i;
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }
}

// Function to display array
void display(int a[], int n) {
    int i;
    printf("\n");
    for (i = 0; i < n; i++) {
        printf("\t%d ", a[i]);
    }
}

// Function to sort the given array (ascending order)
void sort(int a[], int n) {
    int i, j, temp;
    for (i = 0; i < n - 1; i++) {
        for (j = 0; j < n - 1 - i; j++) {
            if (a[j] > a[j + 1]) {
                temp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = temp;
            }
        }
    }
}

// Function to reverse sort the array (descending order)
void revsort(int a[], int n) {
    int i, j, temp;
    for (i = 0; i < n - 1; i++) {
        for (j = 0; j < n - 1 - i; j++) {
            if (a[j] < a[j + 1]) {
                temp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = temp;
            }
        }
    }
}

// First fit memory allocation algorithm
void first_fit(int psize[], int np, int msize[], int nm) {
    int i, j, in_fr = 0, ex_fr = 0, flag[30] = {0};

    for (i = 0; i < np; i++) {
        for (j = 0; j < nm; j++) {
            if (flag[j] == 0 && msize[j] >= psize[i]) {
                flag[j] = 1;
                in_fr += msize[j] - psize[i];
                break;
            }
        }
        if (j == nm) {
            printf("\n\nTHERE IS NO SPACE FOR PROCESS %d", i + 1);
        }
    }

    for (i = 0; i < nm; i++) {
        if (flag[i] == 0)
            ex_fr += msize[i];
    }

    printf("\n\nPROCESSES::");
    display(psize, np);
    printf("\n\nMEMORY HOLES::");
    display(msize, nm);
    printf("\n\nTOTAL INTERNAL FRAGMENTATION = %d", in_fr);
    printf("\n\nTOTAL EXTERNAL FRAGMENTATION = %d", ex_fr);
}

// Best fit memory allocation algorithm
void best_fit(int psize[], int np, int msize[], int nm) {
    int i, j, in_fr = 0, ex_fr = 0, temp[30], flag[30] = {0};

    for (i = 0; i < nm; i++)
        temp[i] = msize[i];

    sort(temp, nm);

    for (i = 0; i < np; i++) {
        for (j = 0; j < nm; j++) {
            if (flag[j] == 0 && temp[j] >= psize[i]) {
                flag[j] = 1;
                in_fr += temp[j] - psize[i];
                break;
            }
        }
        if (j == nm) {
            printf("\n\nTHERE IS NO SPACE FOR PROCESS %d", i + 1);
        }
    }

    for (i = 0; i < nm; i++) {
        if (flag[i] == 0)
            ex_fr += temp[i];
    }

    printf("\n\nPROCESSES::");
    display(psize, np);
    printf("\n\nMEMORY HOLES::");
    display(temp, nm);
    printf("\n\nTOTAL INTERNAL FRAGMENTATION = %d", in_fr);
    printf("\n\nTOTAL EXTERNAL FRAGMENTATION = %d", ex_fr);
}

// Worst fit memory allocation algorithm
void worst_fit(int psize[], int np, int msize[], int nm) {
    int i, j, in_fr = 0, ex_fr = 0, temp[30], flag[30] = {0};

    for (i = 0; i < nm; i++)
        temp[i] = msize[i];

    revsort(temp, nm);

    for (i = 0; i < np; i++) {
        for (j = 0; j < nm; j++) {
            if (flag[j] == 0 && temp[j] >= psize[i]) {
                flag[j] = 1;
                in_fr += temp[j] - psize[i];
                break;
            }
        }
        if (j == nm) {
            printf("\n\nTHERE IS NO SPACE FOR PROCESS %d", i + 1);
        }
    }

    for (i = 0; i < nm; i++) {
        if (flag[i] == 0)
            ex_fr += temp[i];
    }

    printf("\n\nPROCESSES::");
    display(psize, np);
    printf("\n\nMEMORY HOLES::");
    display(temp, nm);
    printf("\n\nTOTAL INTERNAL FRAGMENTATION = %d", in_fr);
    printf("\n\nTOTAL EXTERNAL FRAGMENTATION = %d", ex_fr);
}

// Main function
int main() {
    int ch, np, nm, psize[30], msize[30];

    printf("\nENTER NUMBER OF PROCESSES: ");
    scanf("%d", &np);

    printf("\nENTER SIZES OF PROCESSES: ");
    accept(psize, np);

    printf("\nENTER NUMBER OF MEMORY HOLES: ");
    scanf("%d", &nm);

    printf("\nENTER SIZES OF MEMORY HOLES: ");
    accept(msize, nm);

    while (1) {
        printf("\n\n\t\t**MAIN MENU**");
        printf("\n\n\tMEMORY MANAGEMENT");
        printf("\n\n\t1. FIRST FIT");
        printf("\n\n\t2. BEST FIT");
        printf("\n\n\t3. WORST FIT");
        printf("\n\n\t4. QUIT");
        printf("\n\nENTER YOUR CHOICE: ");
        scanf("%d", &ch);

        switch (ch) {
            case 1:
                printf("\n\nFIRST FIT::\n");
                first_fit(psize, np, msize, nm);
                break;
            case 2:
                printf("\n\nBEST FIT::\n");
                best_fit(psize, np, msize, nm);
                break;
            case 3:
                printf("\n\nWORST FIT::\n");
                worst_fit(psize, np, msize, nm);
                break;
            case 4:
                exit(0);
            default:
                printf("\n\nPLEASE ENTER A CORRECT CHOICE!");
        }
    }

    return 0;
}

OUTPUT:$ gcc -o q12 q12.c
$ ./q12