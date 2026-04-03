## Workflow in RdAgent
Hypothesis generation → Hypothesis (text from LLM, choose factor/model direction)
Hypothesis2Experiment → builds experiment task list:
factor tasks: name/description/formulation/variables
model tasks: name/desc/formulation/architecture/vars/hyperparams
Experiment execution (QA loop): run simulation/training, get feedback
Feedback: factor uses QlibFactorExperiment2Feedback, model uses QlibModelExperiment2Feedback; decision affects next round.