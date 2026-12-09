# VeriPhi

**Verilog RTL generation from natural-language hardware specifications**

VeriPhi is an AI/ML project that explores whether code language models can turn hardware specifications into Verilog register-transfer level (RTL) designs. The repository includes a [Python inference notebook](testing.ipynb) that loads a fine-tuned checkpoint and generates a candidate design from a text prompt.

## What the project demonstrates

- **Domain fine-tuning.** The project used Microsoft Phi-2 to explore adapting a language model to Verilog generation.
- **Model inference.** The notebook uses Hugging Face Transformers and PyTorch to tokenize a prompt, generate a response, and decode the output for inspection.
- **Hardware-aware evaluation.** The broader project explored Phi-2, StarCoder2, and CodeGen. Syntax checks ask whether a candidate compiles. Testbench simulations ask whether it behaves as specified for the cases exercised.

## Run the demo

Clone the repository and install the notebook dependencies in your Python environment.

```bash
git clone https://github.com/rohannai/VeriPhi.git
cd VeriPhi
python -m pip install jupyterlab torch transformers
jupyter lab
```

Open [`testing.ipynb`](testing.ipynb) and run the cells in order. The model and tokenizer download from Hugging Face on first use. The model-loading cell enables `trust_remote_code=True` for the checkpoint.

The notebook starts with this prompt:

```text
Generate a verilog code for 4-bit adder
```

The final cell prints the decoded response. Replace `prompt` with another hardware specification to try a different design. Include port widths and expected behavior when they matter to the design.

## Evaluation scope

The published notebook demonstrates inference with one checkpoint. It prints the model response for manual inspection. Compilation, testbench simulation, and cross-model scoring are separate steps in the broader evaluation workflow.
