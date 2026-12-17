# VeriPhi

**Verilog RTL generation from natural-language hardware specifications**

VeriPhi is an AI/ML project that explores whether code language models can turn hardware specifications into Verilog register-transfer level (RTL) designs. Start with the [4-bit adder inference notebook](testing.ipynb) to follow a hardware prompt through tokenization, generation, and decoding. The [fine-tuning notebook](Finetuning.ipynb) shows the training workflow.

## What the project demonstrates

- **Domain fine-tuning.** The training notebook loads a subset of the Verilog_GitHub dataset and uses supervised fine-tuning to adapt a language model to Verilog generation.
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

Open [`testing.ipynb`](testing.ipynb) and run the cells in order. The inference notebook downloads its listed model checkpoint and tokenizer from Hugging Face on first use. The fine-tuning notebook references a different checkpoint in its inference cells. The model-loading cell enables `trust_remote_code=True`, which can execute code from the checkpoint repository. Review that code before running the notebook.

The notebook starts with this prompt:

```text
Generate a verilog code for 4-bit adder
```

The final cell prints the decoded response. Replace `prompt` with another hardware specification to try a different design. Include port widths and expected behavior when they matter to the design.

## Evaluation scope

The published notebook demonstrates inference with one checkpoint. It prints the model response for manual inspection. Compilation, testbench simulation, and cross-model scoring are separate steps in the broader evaluation workflow.
