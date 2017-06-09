# Description 

Dish observations classified in  cold appetizer, hot appetizer, soup, meat, fish, seafood, vegetable, dessert, main dish, side dish....

#  conversion of the data to Image IO format



### Download and untar of the RSbenchmark data set :

os.system('wget http://research.nii.ac.jp/~andres/official/rsbenchmark.tar -P data/rsbenchmark')
os.chdir('data')
os.system('tar -xf rsbenchmark.tar')
os.chdir('../')


### Conversion of the RSbenchmark dataset into record io format. First we need to make a list that contains all the dish observation files and their categories:

* os.system("python %s/tools/im2rec.py --list=1 --recursive=1 --shuffle=1 --test-ratio=0.2 data/rsbenchmark" %MXNET_HOME)

* os.system("python %s/tools/im2rec.py --num-thread=4 --pass-through=1 data/rsbench data/rsbenchmark" %MXNET_HOME)
