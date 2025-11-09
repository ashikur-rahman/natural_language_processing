🔹 **What is Tokenization?**

Tokenization is the process of **breaking text into smaller units (tokens)** such as words or sentences.

**from transformers import AutoTokenizer**\# Load a pretrained tokenizer (BERT)tokenizer = AutoTokenizer.from\_pretrained("bert-base-uncased")text = "Hugging Face makes NLP easy."tokens = tokenizer.tokenize(text)print("Tokens:", tokens)Tokens: \['hugging', 'face', 'makes', 'nl', '##p', 'easy', '.'\]

🔹 **Breaking Text into Words or Sentences**

\# Word-level splittingwords = text.split()print("Words:", words)Words: \['Hugging', 'Face', 'makes', 'NLP', 'easy.'\]# Word-level splittingwords = text.split()print("Words:", words)# Sentence-level splittingimport nltknltk.download('punkt')nltk.download('punkt\_tab') # Add this line to download the required resourcefrom nltk.tokenize import sent\_tokenizesentences = sent\_tokenize("Hugging Face makes NLP easy. It provides transformers!")print("Sentences:", sentences)