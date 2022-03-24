This roadmap might not be up-to-date.

# NNI NAS Roadmap 2022
https://github.com/microsoft/nni/wiki/[20220323]-NAS-Roadmap-2022

# NNI Roadmap 2020
Backlog is now promoting to a more visible place - pinned issue: [NNI Backlog - welcome to comment and suggest #1917](https://github.com/microsoft/nni/issues/1917). You can find and comment on it on the top of Issues page.


# NNI Roadmap 2019
We typically look out 6 to 12 months and establish topics we want to work on. As we go we learn and our assessment of some of the topics listed changes. Thus, we may add or drop topics as we go.

Items with checkbox [] are work items in progress or finished. Items in bullets * are still in backlog need triage. 

We describe some initiatives as "investigations" which means our goal in the next few months is to better understand the problem and potential solutions before scheduling actual feature work. Once an investigation is done, we will update our plan, either deferring the initiative or committing to it. 

Iteration plans can be found --> [Iteration Plans](https://github.com/Microsoft/nni/wiki/Iteration-Plans).

As always, we will listen to your feedback and adapt our plans if needed.

-------------
# New things on the way
## Framework General Capability
* [ ] TensorFlow 2.0 Support

## Tuner optimization
* [ ] Speed up HPO with intermediate result [#1229](https://github.com/Microsoft/nni/issues/1229) 

## Model compression
* [X] Support automatic model compression on NNI [#876](https://github.com/Microsoft/nni/issues/876)

## Neural architecture search 
* [ ] Latest paper for NAS (AutoML blog/analysis). [#1160](https://github.com/Microsoft/nni/issues/1160) 
* [ ] Support search space recommendation ~[#84](https://github.com/Microsoft/nni/issues/84)~ [#878](https://github.com/Microsoft/nni/issues/878)
* [X] Examples: Add RL example on NNI, and think about optimization opportunities [#872](https://github.com/Microsoft/nni/issues/872)

## Others
* [X] Assign dedicated resources (such as GPU) to Tuner [#874](https://github.com/Microsoft/nni/issues/874)



-------------
# Features released in NNI 1.0
### Tuners and Assessors
* [X] Enable ealy stopped trials data for tuners. [#843](https://github.com/Microsoft/nni/issues/843)
* [X] New Tuner: BOHB. [#844](https://github.com/Microsoft/nni/issues/844)
* [X] Provide easy-to-use interface for neural architecture search [#869](https://github.com/Microsoft/nni/issues/869)
* [X] New Tuner: Design a general and efficient tuner for NAS [#870](https://github.com/Microsoft/nni/issues/870)
* [X] Paralize TPE [#1052](https://github.com/Microsoft/nni/issues/1052)

### Trials, Metrics, Experiements and Examples
* [X] Ability to compare experiments [#881](https://github.com/Microsoft/nni/issues/881)
* [X] Ability to generate analysis results report after the experiement execution [#880](https://github.com/Microsoft/nni/issues/880)
* [X] Retrieve the values of the metrics in a programmatic way [#868](https://github.com/Microsoft/nni/issues/868)

### Training Service
* [X] Work out a plan for HDFS quota handling and authentication in NNI. [#836](https://github.com/Microsoft/nni/issues/836)
* Assign dedicated resources (such as GPU) to Tuner [#874](https://github.com/Microsoft/nni/issues/874)
* Show PAI job link in NNI trial section. [#837](https://github.com/Microsoft/nni/issues/837)
* NNI CTRL support HDFS trial query from PAI [#884](https://github.com/Microsoft/nni/issues/884)
* PAI Integration: fault tolerance for trial failure (when trials having dependency) [#883](https://github.com/Microsoft/nni/issues/883)

### Web Portal
* [X] add intermediate result graph [#839](https://github.com/Microsoft/nni/issues/839)
* [X] optimize hyper-parameter graph [#840](https://github.com/Microsoft/nni/issues/840) 
* [X] support intermediate result is dict [#824](https://github.com/Microsoft/nni/issues/824) 

### Onboarding and Upgrading Experience
* [X] Support NNI local mode on Windows [#875](https://github.com/Microsoft/nni/issues/875)
* [X] Support NNI remote mode on Windows [#1053](https://github.com/Microsoft/nni/issues/1053) 
* [X] Support NNI PAI mode on Windows [#1051](https://github.com/Microsoft/nni/issues/1051) 
* [X] Inconsistent version on different machine.  [#859](https://github.com/Microsoft/nni/issues/859) 

### Docs,Blogs,Samples,Articles ###
* [X] Doc for "how to implement your own training service" [#838](https://github.com/Microsoft/nni/issues/838)

-------------
## Long term Architecture Investigation
* _investigations_: NNI for tuning system parameters [#860](https://github.com/Microsoft/nni/issues/860) 
* [X] Auto feature extraction [#877](https://github.com/Microsoft/nni/issues/877) 

