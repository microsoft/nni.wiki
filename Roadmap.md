# [Draft] NNI Roadmap 2019
We typically look out 6 to 12 months and establish topics we want to work on. As we go we learn and our assessment of some of the topics listed changes. Thus, we may add or drop topics as we go.

We describe some initiatives as "investigations" which means our goal in the next few months is to better understand the problem and potential solutions before scheduling actual feature work. Once an investigation is done, we will update our plan, either deferring the initiative or committing to it. 

Iteration plans can be found --> [Iteration Plans](https://github.com/Microsoft/nni/wiki/Iteration-Plans).

As always, we will listen to your feedback and adapt our plans if needed.

-------------
### Tuners and Assessors
1. Tuner and assessor compete for the same message queue, assessor may starve tuner. #841 @chicm-ms 
2. Enable ealy stopped trials data for tuners. #843 @chicm-ms 
3. New Tuner: BOHB. #844 @PurityFan 

### Training Service
1. Work out a plan for HDFS quota handling and authentication in NNI. #836 @yds05 
2. Show PAI job link in NNI trial section. #837 @yds05 
3. Doc for "how to implement your own training service"#838 @yds05 

### Web Portal
1. add intermediate result graph #839 @lvybriage 
2. optimize hyper-parameter graph #840 @lvybriage 
3. support intermediate result is dict #824 @lvybriage 

_To be updated_