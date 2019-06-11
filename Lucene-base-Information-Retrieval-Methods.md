This project reproduced Lucene-base Information Retrieval methods for code search, which focus more on Query Expansion and modifying similarity calculation approach to improve conventional code search performance.

These methods includes:
* [Base Lucene](###Base%20Lucene)
* [WordNet](###WordNet)
* [QECK](###QECK%20model)
* [CodeHow](###CodeHow%20model)

# Dependency
> Tested in Ubuntu 16.04
* Lucene Core 7.4.0

# Code Structures

 - `main/java/CS/evalution/`: This module contains several measuring metrics definition and their implementation, including MAP, MRR, NDCG, Precision, Recall, F-score, First Position, etc.

 - `main/java/CS/methods/`: This module contains implementation of above information retrieval methods as well as their corresponding bonus required prerequisites.

 - `main/java/CS/model/`: This module contains necessary data model for serialization and other bottomed supporting model.

 - `main/java/CS/similarity/`: This module contains modifications on similarity in the comparison process.

 - `main/java/CS/Util/`: This module contains several utilities that preprocess the data, including static configuration, loading train and test dataset, evaluation and dataset format conversion.

 - `test/java/CS/index/`: This module contains implementations of index process.

 - `test/java/CS/search/`: This module contains implementations of search process.

# Usage

## Data Preparation
To build corresponding indexes and run searching process, the [Cosbench dataset](https://github.com/BASE-LAB-SJTU/CSES_IR/wiki/CosBench) should be downloaded.

## Configuration
Edit hyper-parameters and settings in [`java/CS/Util/ConfigUtil.java`](https://github.com/BASE-LAB-SJTU/CSES_IR/blob/master/src/main/java/CS/Util/ConfigUtil.java)

## Search and Evaluation
All searching and evaluating process is presented in a programmatic approach. 

Edit corresponding files in `test/java/CS/ReportUtil/` and `test/java/CS/luceneIndex`.

# Implementations
This module introduces how we represents these models in accordance with corresponding papers.
****
## Base Lucene
We take basic Lucene implementation as baseline, for default BM25 similarity and inverted index performs well in scenarios that there are high co-occurrence between query words and documents text, and multiple variations stem from this basic design.

Relevent codes consist of :
 * `test/java/CS/index/baseIndex` 
 * `test/java/CS/search/baseSearch`

About how base lucene engine works, view [this](http://www.lucenetutorial.com/basic-concepts.html)

## [LuSearch](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=7081874)
From paper ["Query Expansion via WordNet for Effective Code Search"](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=7081874).

This code search method focus on an attempt on query expansion. 

This method addresses this issue that faced with words in query have multiple similar semantics in the source code. This approach extends a query with synonyms generated from WordNet : extracts natural language phrases from source code identifiers, matches expanded queries with these phrases, and sorts the search results. 

Relevant codes consist of :
 * `test/java/CS/search/LuSearch`:
    
    LuSearch method uses the same index built by base lucene. Differently when running searching process, WordNet needs to build different analyzers from standard analyzer.
    ```
        Analyzer analyzer = new WordnetQueryAnalyzer();
    ```
 * `main/java/CS/methods/Wordnet/WordnetQueryAnalyzer`:
    In Wordnet Analyzer, we build Wordnet synonym wordset from external dataset and then apply this wordset to each token in original token stream.

****
## [QECK model](https://arxiv.org/ftp/arxiv/papers/1703/1703.01443.pdf)

From paper ["Query Expansion Based on Crowd Knowledge for Code Search"](https://arxiv.org/ftp/arxiv/papers/1703/1703.01443.pdf).

This code search method focus on an attempt on query expansion. 

The authors proposed Query Expansion based on Crowd Knowledge (QECK), a novel technique to improve the performance of code search algorithms. QECK identifies software-specific expansion words from the high quality pseudo relevance feedback question and answer pairs on Stack Overflow to automatically generate the expansion queries. 

Relevant codes consist of :
 * `test/java/CS/index/QECKSoIndex`:
    
    Apart from general index, QECK method needs to index huge dataset from stack overflow website, thus this class build index for gaining puerdo relevance feedback in the searching process.

 * `test/java/CS/search/QECKSearch`:
    
    We use two rounds of query to implement the work of QECK: first gain PRF from query in stackoverflow index, then get words from returned candidates to assemble expanded query.

    In both rounds, we use [FuncScoreQuery](lucene.apache.org/core/7_4_0/queries/org/apache/lucene/queries/function/FunctionScoreQuery.html) (Lucene API) to simulate complex similarity calculation between given query and document, for `FuncScoreQuery` provide custom score calculation among multiple fields instead of simple boost.

****
## [CodeHow model](http://cse.sjtu.edu.cn/~zhao/pub/pdf/ase2015b.pdf)

From paper ["CodeHow: Effective Code Search based on API Understanding and Extended Boolean Model"](http://cse.sjtu.edu.cn/~zhao/pub/pdf/ase2015b.pdf).

To address the issue that existing tools lack of query understanding ability, the author proposes CodeHow that can recognize potential APIs, expand the query with the APIs and performs code retrieval by applying the Extended Boolean model, which considers the impact of both text similarity and potential APIs on code search. 

Relevant codes consist of :
 * `test/java/CS/index/CodeHowAPIIndex`:
    
    CodeHow needs to index potential APIs for API understanding, thus this class builds API index from Java SE API documents.

 * `test/java/CS/search/CodeHowSearch`:

    The search process of CodeHow.

 * `main/java/CS/methods/CodeHow/ExpandQueryBuilder`:
    According to the paper, we first find K potential API from given query and calculate their scores. Then for each potential API, we formulate extend boolean query to search on the whole document set. At last we added up all these querys as well as the pure text similarity query to assemble a sum query and get top K candidates from the ranking result. 

    Each sub-query and wrapped query in this procedure is implemented by `FuncScoreQuery`


    
    
