Input file (ARFF):

    @relation EXP
    @attribute category {a, b}
    @attribute text string
    @data
    a,"Example. Exemplo de uma mensagem."
    b,"Cats dogs birds zoo"

## Convert string to attribute to numeric attributes
Weka has a built-in function called StringtoWordVector for this purpose.

    java -cp $path_to_weka -Xmx1024m weka.filters.unsupervised.attribute.StringToWordVector –b -i train_file.arff -o train_transformed_file.arff -r test_file.arff –s test_transformed_file.arff -R 2 -W 5000 -C -T -I -N 1 -L -M 2 -tokenizer "weka.core.tokenizers.WordTokenizer -delimiters \" \\r \""

Arguments list and adicional info: [StringToWordVector](http://weka.sourceforge.net/doc.dev/weka/filters/unsupervised/attribute/StringToWordVector.html)

## Train a classifier with cross-validation
1. Multinomial Naive Bayes ([MNB weka webpage](http://weka.sourceforge.net/doc.dev/weka/classifiers/bayes/NaiveBayesMultinomial.html))

2. k-Nearest Neighbors ([kNN weka webpage](http://weka.sourceforge.net/doc.dev/weka/classifiers/lazy/IBk.html))

3. Support Vector Machine ([SVM weka webpage](http://weka.sourceforge.net/doc.dev/weka/classifiers/functions/SMO.html))


General parameters    

    path_to_weka='/Applications/weka/weka-3-6-0.jar' (directory where weka is installed)
    -x=10 (n-folds. Necessary for cross-validation.)   
    -c=1 (index of the class)


kNN parameters
    
    -k=3 (number of neighbors)

SVM parameters    

    -exp=2 (polynomial degree)

#### Multinomial Naive Bayes   

    java -cp $path_to_weka -Xmx1024m weka.classifiers.bayes.NaiveBayesMultinomial  -t train_transformed_file.arff -d mnb_train_transformed_file.model -x 10 -c 1 -o > mnb_train_transformed_file_results_cv.results

#### k-Nearest Neighbors   

    java -cp $path_to_weka -Xmx1024m weka.classifiers.lazy.IBk -t train_transformed_file.arff -d knn_train_transformed_file.model -K $k -c 1 -x 2 -o > knn_train_transformed_file_results_cv.results

#### Support Vector Machine

    java -cp $path_to_weka -Xmx1024m weka.classifiers.functions.SMO -C 1.0 -L 0.001 -P 1.0E-12 -N 0 -V -1 -W 1 -x 10 -o -t train_transformed_file.arff -d svm_train_transformed_file.model -K "weka.classifiers.functions.supportVector.PolyKernel -E $exp" -c 1 > svm_train_transformed_file_results_cv.results

## Test a classifier
#### Multinomial Naive Bayes   

    java -cp $path_to_weka -Xmx1024m weka.classifiers.bayes.NaiveBayesMultinomial -l mnb_train_transformed_file.model -T test_transformed_file.arff -c 1 -o -i > mnb_test_transformed_file.results

#### k-Nearest

     java -cp "$path_weka" -Xmx1024m weka.classifiers.lazy.IBk -l knn_train_transformed_file.model -T test_transformed_file.arff -c 1 -o -i > knn_test_transformed_file.results

#### Support Vector Machine
    java -cp $path_to_weka -Xmx1024m weka.classifiers.functions.SMO -l svm_train_transformed_file.model -T test_transformed_file.arff -c 1 -o -i> svm_test_transformed_file.results

## Predict
#### k-Nearest Neighbors   
    java -cp $path_to_weka -Xmx1024m weka.classifiers.lazy.IBk -l knn_train_transformed_file.model -T predict_transformed_file.arff -c 1 -o> knn_predictions.results