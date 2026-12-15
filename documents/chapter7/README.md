# LLM Text Steganography

This project implements text steganography based on large language models (LLMs), using the GPT-2 model to hide information in generated text. It includes two encoding methods: Huffman Coding and Fixed Length Coding (FLC).

## Features

- Implements steganography in GPT-2 text generation
- Supports two encoding methods:
  - Huffman Coding
  - Fixed Length Coding (FLC)
- Generates both stego text and normal text for comparison

## Requirements

- Python 3.8+
- PyTorch
- Transformers
- CUDA (optional, for GPU acceleration)

## Installation

Install the dependencies:

```bash
pip install torch # For GPU, make sure to install the GPU build of torch
pip install transformers
pip install jupyter
```

## Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook llm_stega.ipynb
```

2. The notebook has three main parts:
   - Huffman coding implementation
   - Fixed Length Coding (FLC) implementation
   - Text generation and steganography

3. Generate stego text:
   - Choose an encoding method (Huffman coding or FLC)
   - Set the parameters (the encoding k value)
   - Run the main function with a custom prompt

Example code:
```python
# Initialize the steganography handler
k = 2
handle = Huffman(k=2**k, bits=bits)
# Or use FLC
# handle = FLC(k=k, bits=bits)

# Generate text with hidden information
prompt = "Hello, I'm"
stega_output, normal_output = generate_text_with_steganography(
    model, tokenizer, prompt, handle
)
```

## Output Files

The program generates two text files:
- `outputs-gpt2-stega.txt`: the stego text
- `outputs-gpt2-normal.txt`: the text that would normally be generated without the steganography constraint

## Notes

- The GPT-2 model is downloaded automatically on first run. If you are in mainland China, you can download GPT-2 in advance from the mirror https://hf-mirror.com. You can also use other LLMs.
- Make sure you have enough disk space (the model is about 500MB)
- A CUDA-capable GPU is recommended for better performance
- The length of the hidden message affects the length of the generated text

## How It Works

1. Embedding process:
   - Convert the secret message into a binary sequence
   - Generate text with the GPT-2 model
   - Embed the message bits into the generated text through the encoding method

2. Decoding process:
   - Use the same GPT-2 model and context
   - Extract the hidden bits from the text through the decoding method
   - Convert the binary sequence back into the original message
