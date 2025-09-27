## AgentCPM-GUI-8B

### Inference

```bash
# aitz_test
python run_predict_minicpm.py --model_path ../model/AgentCPM-GUI --output_dir ./eval_results/AgentCPM-GUI/aitz_test --data_name aitz_test

# chinese_app_test
python run_predict_minicpm.py --model_path ../model/AgentCPM-GUI --output_dir ./eval_results/AgentCPM-GUI/chinese_app_test --data_name chinese_app_test

# android_control_high_test
python run_predict_minicpm.py --model_path ../model/AgentCPM-GUI --output_dir ./eval_results/AgentCPM-GUI/android_control_high_test --data_name android_control_high_test
```

### Eval

```bash
# aitz_test
python run_eval_agent.py --input_path ./eval_results/AgentCPM-GUI/aitz_test/all.jsonl --output_dir ./eval_results/AgentCPM-GUI/aitz_test/results --data_name aitz_test

# chinese_app_test
python run_eval_agent.py --input_path ./eval_results/AgentCPM-GUI/chinese_app_test/all.jsonl --output_dir ./eval_results/AgentCPM-GUI/chinese_app_test/results --data_name chinese_app_test

# android_control_high_test
python run_eval_agent.py --input_path ./eval_results/AgentCPM-GUI/android_control_high_test/all.jsonl --output_dir ./eval_results/AgentCPM-GUI/android_control_high_test/results --data_name android_control_high_test --eval_android_control
```