# Chinese-English Neural Machine Translation with Attention

A neural machine translation project for translating Mandarin Chinese sentences into English using a sequence-to-sequence architecture with attention.

The model uses a bidirectional LSTM encoder, a unidirectional LSTM decoder, post-embedding 1D convolution, multiplicative attention, beam search decoding, and BLEU evaluation.

Overview

This project implements a Chinese-to-English neural machine translation system. The goal is to map a source sentence in Chinese into a fluent English translation.

The core architecture is:

Chinese source sentence
        ↓
Source embeddings
        ↓
1D convolution over embeddings
        ↓
Bidirectional LSTM encoder
        ↓
Multiplicative attention
        ↓
LSTM decoder
        ↓
Target vocabulary projection
        ↓
English translation
Model Architecture

The model consists of the following components:

Source and target embeddings for converting token IDs into dense vectors.
Post-embedding 1D convolution to capture local subword and character-level patterns.
Bidirectional LSTM encoder to encode the source sentence using both left-to-right and right-to-left context.
Unidirectional LSTM decoder to generate the target sentence token by token.
Multiplicative attention to allow the decoder to focus on relevant source-side hidden states at each decoding step.
Beam search decoding to search for better translation candidates.
BLEU evaluation to measure translation quality against reference translations.

# Results

The best model achieved:

Corpus BLEU: 19.3

This result was obtained on the provided Chinese-English test set using beam search decoding.

# Example Translations

| Source | Reference Translation | Model Translation |
|---|---|---|
| 据一八八四年统计,因拥有财产而必须纳税的英国人八三二人,华人六四七人。 | according to historical documents, there were 832 propertied, tax-paying british subjects in hong kong in 1880 compared to 647 chinese. | according to the provision of property, the number of hong kong residents in hong kong must be kept in the eight-888 people. |
| 而根据中国旅游市场的逐渐发展,有分析认为,这些景区的门票价格还可能继续上涨。 | and with the gradual development of china's tourism market, some analysts believe that the admission prices to these scenic destinations will probably continue to rise. | according to the development of china's tourism market, analysis of price prices may still continue to continue to rise. |
| 我们有些人认为,这一行动如果从一开始就进行公开和透明的磋商过程,可能就不会这么别扭了。 | some here feel that this exercise could have followed a less torturous path if there had been an open and transparent process of consultations from the outset. | some of these people think that such actions would not be made by the end of the year. |
| "现在很高兴见到一国两制落实,香港人享受到这制度带来的成果。 | " and we have been delighted how the ' one country, two systems ' formula has worked out for the people of hong kong. | i am pleased to see the results of the two systems of the two systems and hong kong people in hong kong. |
| 公诉人已经就此裁决提出上诉,所以分庭将他假释到法国。 | this judgement has been appealed by the prosecutor, and so the chamber ordered his conditional release to france. | the prosecutor has already made a appeal on the appeal and the chamber was transferred to france. |