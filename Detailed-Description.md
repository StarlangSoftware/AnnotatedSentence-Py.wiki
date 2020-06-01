+ [AnnotatedCorpus](#annotatedcorpus)
+ [AnnotatedSentence](#annotatedsentence)
+ [AnnotatedWord](#annotatedword)
+ [Automatic Annotation](#automatic-annotation)


## AnnotatedCorpus

İşaretlenmiş corpusu yüklemek için

	AnnotatedCorpus(self, folder: str, pattern: str = None)
	a = AnnotatedCorpus("/Turkish-Phrase", ".train")
	b = AnnotatedCorpus("/Turkish-Phrase")

Bir AnnotatedCorpus'daki tüm cümlelere erişmek için

	for i in range(a.sentenceCount()):
		annotatedSentence = a.getSentence(i)
		....

## AnnotatedSentence

Bir AnnotatedSentence'daki tüm kelimelere ulaşmak için de

	for j in range(annotatedSentence.wordCount()):
		annotatedWord = annotatedSentence.getWord(j)
		...

## AnnotatedWord

İşaretlenmiş bir kelime AnnotatedWord sınıfında tutulur. İşaretlenmiş kelimenin morfolojik
analizi

	getParse(self) -> MorphologicalParse

İşaretlenmiş kelimenin anlamı

	getSemantic(self) -> str

İşaretlenmiş kelimenin NER anotasyonu

	getNamedEntityType(self) -> NamedEntityType

İşaretlenmiş kelimenin özne, dolaylı tümleç, vs. shallow parse tagı

	getShallowParse(self) -> str

İşaretlenmiş kelimenin dependency anotasyonu

	getUniversalDependency(self) -> UniversalDependencyRelation
	
## Automatic Annotation

Bir cümlenin Predicatelarını otomatik olarak belirlemek için

	TurkishSentenceAutoPredicate(self, framesetList: FramesetList)

sınıfı kullanılır. Örneğin,

	a = TurkishSentenceAutoPredicate(FramesetList())
	a.autoPredicate(sentence)

ile sentence cümlesinin predicateları otomatik olarak işaretlenir.

Bir cümlenin argümanlarını otomatik olarak belirlemek için

	TurkishSentenceAutoArgument()

sınıfı kullanılır. Örneğin,

	a = TurkishSentenceAutoArgument()
	a.autoArgument(sentence)

ile sentence cümlesinin argümanları otomatik olarak işaretlenir.

Bir cümlede adlandırılmış varlık tanıma yapmak için

	TurkishSentenceAutoNER()

sınıfı kullanılır. Örneğin,

	a = TurkishSentenceAutoNER()
	a.autoNER(sentence)

ile sentence cümlesinde varlık tanıma otomatik olarak yapılır.

Bir cümlede anlamsal işaretleme için

	TurkishSentenceAutoSemantic()

sınıfı kullanılır. Örneğin,

	a = TurkishSentenceAutoSemantic()
	a.autoSemantic(sentence)

ile sentence cümlesinde anlamsal işaretleme otomatik olarak yapılır.
