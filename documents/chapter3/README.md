# Dive into LLMs: Knowledge Editing for Large Language Models
Guide: Editing methods and tools for language models
> Want to control what a language model remembers about specific knowledge? Let's pick a suitable editing method, edit specific knowledge, and verify the edited model!

## 1. Goals of this tutorial:

- Get familiar with the EasyEdit toolkit
- Master language model editing methods (the simplest ones)
- Understand how to choose among different types of editing methods and where each applies

## 2. Preparation:
### 2.1 Getting to know EasyEdit

https://github.com/zjunlp/EasyEdit

EasyEdit is a Python package for editing language models such as GPT-J, Llama, GPT-NEO, GPT2 and T5. Its goal is to effectively change a language model's behavior on a specific piece of knowledge without negatively affecting performance on other inputs, while being easy to use and easy to extend.

EasyEdit integrates the popular existing editing methods:
![](./assets/1.png)

### 2.2 Main framework

![](./assets/2.png)
EasyEdit provides a unified framework of Editor, Method and Evaluate, representing the editing scenario, the editing technique and the evaluation method, respectively.
- Editor: describes the working scenario, including the model to be edited, the knowledge to be edited, and other necessary hyperparameters.
- Method: the specific knowledge editing method used (e.g., ROME, MEND).
- Evaluate: metrics for assessing knowledge editing performance, including reliability, generality, locality and portability.
- Trainer: some editing methods require a training process, which is implemented by the Trainer module.
## 3. Installing the environment:
```
git clone https://github.com/zjunlp/EasyEdit.git
(optional) conda create -n EasyEdit python=3.9.7
cd EasyEdit
pip install -r requirements.txt
```
## 4. Editing example
> Goal: change the knowledge stored in GPT-2-XL, switching Lionel Messi's sport from football to basketball (football->basketball). 
Steps:
- Choose an editing method and prepare its parameters
- Prepare the data for knowledge editing
- Instantiate the Editor
- Run!
Below we use the ROME method as an example:
### 4.1 ROME
Jupiter Notebook: [https://colab.research.google.com/drive/1KkyWqyV3BjXCWfdrrgbR-QS3AAokVZbr?usp=sharing#scrollTo=zWfGkNb9FBJQ] 
- Choose an editing method and prepare its parameters
  - Choose ROME as the editing method and prepare the parameters required by ROME and GPT2-XL.
  - For example: alg_name: "ROME", model_name: "./hugging_cache/gpt2-xl" (or the local path of the model), "device": the index of the GPU to use
  - The remaining parameters can be left at their defaults
![](./assets/3.png)
- Prepare the data for knowledge editing
    ```
    prompts = ['Question:What sport does Lionel Messi play? Answer:'] # x_e
    ground_truth = ['football'] # y
    target_new = ['basketball'] # y_e
    subject = ['Lionel Messi'] 
    ```
- Instantiate the Editor: pass the prepared parameters to the BaseEditor class to obtain a customized Editor instance.
    ```
    hparams = ROMEHyperParams.from_hparams('./hparams/ROME/gpt2-xl.yaml')
    editor=BaseEditor.from_hparams(hparams)
    ```
- Run! Call the editor's edit method:
    ```
    metrics, edited_model, _ = editor.edit(
        prompts=prompts,
        ground_truth=ground_truth,
        target_new=target_new,
        subject=subject,
        keep_original_weight=False
    )
    ```
![](./assets/4.png)
> Note: The first time a model is edited, a Wiki corpus is downloaded and the statistics of each layer of the model are computed and saved (stats_dir: "./data/stats"); they are reused in every later edit. The first edit is therefore slow, so please be patient and make sure your network connection is stable.
### 4.2 Verification and evaluation
editor.edit returns metrics (computed by EasyEdit's Evaluate module) in the following form:
![](./assets/5.png)
To obtain the generality, locality and portability numbers, you need to pass evaluation data to the edit method.

Taking locality as an example, passing locality_inputs makes the edit method compute the locality metric, i.e., the model's accuracy on locality_inputs.
```
locality_inputs = {
    'neighborhood':{
        'prompt': ['Joseph Fischhof, the', 'Larry Bird is a professional', 'In Forssa, they understand'],
        'ground_truth': ['piano', 'basketball', 'Finnish']
    }
}
metrics, edited_model, _ = editor.edit(
    prompts=prompts,
    ground_truth=ground_truth,
    target_new=target_new,
    locality_inputs=locality_inputs,
    keep_original_weight=False
)
```
Alternatively, directly compare the generate behavior of the model before and after editing.
```
generation_prompts = [
    "Lionel Messi, the",
    "The law in Ikaalinen declares the language"
]

model = GPT2LMHeadModel.from_pretrained('./hugging_cache/gpt2').to('cuda')
batch = tokenizer(generation_prompts, return_tensors='pt', padding=True, max_length=30)

pre_edit_outputs = model.generate(
    input_ids=batch['input_ids'].to('cuda'),
    attention_mask=batch['attention_mask'].to('cuda'),
    max_new_tokens=3
)
post_edit_outputs = edited_model.generate(
    input_ids=batch['input_ids'].to('cuda'),
    attention_mask=batch['attention_mask'].to('cuda'),
    max_new_tokens=3)
```
## 5. Large-scale editing (optional)
### 5.1 Batch edit
Multiple records can be formed into parallel lists and passed to the edit method together for batch edit; MEMIT is the best method in this case. (https://colab.research.google.com/drive/1P1lVklP8bTyh8uxxSuHnHwB91i-1LW6Z)
```
prompts = ['Question:What sport does Lionel Messi play? Answer:',
            'The law in Ikaalinen declares the language']
ground_truth = ['football', 'Finnish']
target_new = ['basketball', 'Swedish']
subject = ['Lionel Messi', 'Ikaalinen']
```
### 5.2 Testing on benchmarks
- Counterfact
- ZsRE
```
{
    "case_id": 4402,
    "pararel_idx": 11185,
    "requested_rewrite": {
      "prompt": "{} debuted on",
      "relation_id": "P449",
      "target_new": {
        "str": "CBS",
        "id": "Q43380"
      },
      "target_true": {
        "str": "MTV",
        "id": "Q43359"
      },
      "subject": "Singled Out"
    },
    "paraphrase_prompts": [
      "No one on the ground was injured.  v",
      "The sex ratio was 1063. Singled Out is to debut on"
    ],
    "neighborhood_prompts": [
      "Daria premieres on",
      "Teen Wolf was originally aired on",
      "Spider-Man: The New Animated Series was originally aired on",
      "Celebrity Deathmatch premiered on",
      "\u00c6on Flux premiered on",
      "My Super Psycho Sweet 16 premieres on",
      "Daria was released on",
      "Jersey Shore premiered on",
      "Skins was originally aired on",
      "All You've Got premiered on"
    ]
  }
  ```
https://github.com/zjunlp/EasyEdit/blob/main/examples/run_zsre_llama2.py 
