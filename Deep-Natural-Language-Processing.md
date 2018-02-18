## Table of Contents
* [Natural Language Processing (NLP)](#natural-language-processing-nlp)
* [Classical vs DNLP](#classical-vs-dnlp)
* [Bag-of-Words Models](#bag-of-words-models)
* [Seq2Seq](#seq2seq)
* [Greedy Decoding](#greedy-decoding)
* [Beam Search Decoding](#beam-search-decoding)
* [Attention Mechanisms](#attention-mechanisms)

## Natural Language Processing (NLP)
Natural Language Processing consists of teaching machines to understand what is said in spoken and written words. For example: when you dictate something into your iPhone/Android device, that is then converted to text – this is done by using an NLP algorithm.

NLP can be used in:
* Speech Transcription
* Neural Machine Translation (NMT)
* Chatbots
* Q&A
* Text Summarization
* Image Captioning
* Video Captioning

![NLP Diagram](https://acius.co.uk/wp-content/themes/acius/machine_learning/imgs/nlp/nlp-diagram.png)

## Classical vs DNLP
Classic model examples:
* If / Else Rules (old Chatbot method)
   * Someone asks a question, we give them a response
   * All answers are predetermined
* Audio frequency components analysis (Speech Recognition)
   * Done by looking at sound waves via the frequency & time
   * We compare these to prerecorded words
* Bag-of-words model (Classification)
   * For example: you have a list of comments, some are positive and some are negative
   * All of these words are put into a bag. The model calculates how often the word great (for example) comes up with a 1 
     and pool with a 0 (1 being positive, 0 being negative)

Deep Natural Language Processing example:

A convolutional neural network for text recognition (Classification)
* Words are processed through embedding of words into a matrix
* These words are the passed through the same process as how images are processed within a convolutional neural network

![Deep Natural Language Processing Example](https://acius.co.uk/wp-content/themes/acius/machine_learning/imgs/nlp/dnlp-example.png)

Seq2Seq model example:

Seq2Seq (many applications)

![Seq2Seq Example](https://acius.co.uk/wp-content/themes/acius/machine_learning/imgs/nlp/seq2seq-example.png)

## Bag-of-Words Models
Bag-of-Words is a vector of 0s for each word within a sentence. Every word has a position within this vector and when it is within a chosen sentence, +1 is added to that position within the vector. There are a total of 3 vectors that are placeholders for additional elements, for example:
* SOS - Start of sentence
* EOS - End of sentence
* Special Words - Every other word that is not within the vector of our chosen words

![Bag-of-Words Vector](https://acius.co.uk/wp-content/themes/acius/machine_learning/imgs/nlp/bag-of-words-vector.png)

In the image example, we want to come up with a reply to the 'Checking if you are back to Oz'. The response to this needs to be a yes or a no. Here is an image with some example training data:

![Bag-of-Words Training Data](https://acius.co.uk/wp-content/themes/acius/machine_learning/imgs/nlp/bow-training-data.png)

Using this data, we would convert the sentences into vectors. These vectors would be the same size and consist of the same words/format. We use the training data on a model, a Logistic Regression is a common model used for this. This would then provide us with information on the training data. Then a new question would be supplied as test data which then provides us with a yes or no response.

Alternatively, we could use a neural network to identify the answer to this question, this would be deep natural language processing. Some issues that consist with the Bag-of-Words model:
* Fixed-sized input
* Doesn't take word order into account - sentences rely on the word order to understand the context
* Fixed-sized output

## Seq2Seq
Seq2Seq models use recurrent neural networks. 

![Seq2Seq Examples](https://acius.co.uk/wp-content/themes/acius/machine_learning/imgs/nlp/seq2seq-examples.png)

Each box is a whole layer of neurons. Using our example from the bag-of-words model, we are going to create a many to many model.

![Many to Many Vector](https://acius.co.uk/wp-content/themes/acius/machine_learning/imgs/nlp/many-to-many-vector.png)

Within our 20,000 elements long vector, we take the position of each word and create a new vector of those positions. If the words in our sentence are not within our vector, we mark the position of it as 0. SOS will always be 1 and EOS will always be a 2. Seq2Seq consists of 2 recurrent neural networks, one is called the encoder and one is called the decoder.

The values are fed into our recurrent neural network and when the sentence reaches the end, it starts providing a predicted output. For the total number of values in our original vector, we would get that total number as possible predictions (in this case it would be 20k per word).

![DNLP Layout](https://acius.co.uk/wp-content/themes/acius/machine_learning/imgs/nlp/dnlp-layout.png)

## Greedy Decoding


## Beam Search Decoding


## Attention Mechanisms
