QECK From paper ["Query Expansion Based on Crowd Knowledge for Code Search"](https://arxiv.org/ftp/arxiv/papers/1703/1703.01443.pdf).

This code search method focused on an attempt on query expansion. 

The authors proposed Query Expansion based on Crowd Knowledge (QECK), a novel technique to improve the performance of code search algorithms. QECK identifies software-specific expansion words from the high quality pseudo relevance feedback question and answer pairs on Stack Overflow to automatically generate the expansion queries. 

# Code Structures

Relevant codes consist of :
 * `test/java/CS/index/QECKSoIndex`:
    
    Apart from general index, QECK needs to index huge dataset from stack overflow website, thus this class build index for gaining puerdo relevance feedback in the searching process.

 * `test/java/CS/search/QECKSearch`:
    
    We use two rounds of query to implement the work of QECK: first gain PRF from query in stackoverflow index, then get words from returned candidates to assemble expanded query.

    In both rounds, we use [FuncScoreQuery](lucene.apache.org/core/7_4_0/queries/org/apache/lucene/queries/function/FunctionScoreQuery.html) (Lucene API) to simulate complex similarity calculation between given query and document, for `FuncScoreQuery` provide custom score calculation among multiple fields instead of simple boost.

# Usage

## Data Preparation
* Download [Cosbench dataset](https://github.com/BASE-LAB-SJTU/CSES_IR/wiki/CosBench).
* Set the path of the codebase of CosBench to `Config.Util/codebaseOrigin`.
* Download [QA posts from Stackoverflow](https://archive.org/download/stackexchange/stackoverflow.com-Posts.7z).
and keep only java tag posts. Then convert the data into Json format:

    ```
    [   
        {
            "id" : "xxx",
            "q" : "xxx",
            "a" : "xxx",
            "qScore" : "xxx",
            "aScore" : "xxx"
        },
        ...
    ]
    ```
    where "q" is the content of question, "a" is the content of answer, "qScore" is the score of question, "aScore" is the score of answer. More information of them could be seen at [origin paper](https://arxiv.org/ftp/arxiv/papers/1703/1703.01443.pdf).

* Set the path of the directory of SO jsons to `Config.Util/SOOrigin`.

## Index
* Set the output path of index for codebase to `Config.Util/codebaseIndex`.
* Run `test/java/CS/index/baseIndex`.
* Set the output path of index for SOQA to `Config.Util/SOIndex`.
* Run `test/java/CS/index/QECKSoIndex`.

## Search
* Run `test/java/CS/search/QECKSearch/search` with a query.

## Evaluation
* Set the path of the QAset of CosBench to `Config.Util/QASet`.
* Set the output path of evaluation result to `Config.Util/QECKResult`.
* Run `test/java/CS/search/QECKSearch/evaluation`.