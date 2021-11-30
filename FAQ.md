([русская версия](https://github.com/Konard/LinksPlatform/wiki/%D0%A7%D0%90%D0%92%D0%9E))

## Where is [FAQ](https://en.wikipedia.org/wiki/FAQ)?
 * It is finally here!

## What is it?
 * This a research project that aims to improve the efficiency of [computer systems](https://en.wikipedia.org/wiki/Computer) both inside and outside. This is done using simplification, encouraging openness, increasing availability to people (via speeding up an understanding of systems), reduction of resources required for storage and processing of information.

## What does the name Links Platform mean?
 * This does mean that Links Platform is a [platform](https://en.wikipedia.org/wiki/Computing_platform) that is based on a concept of a link.

## What does the Link mean?
 * Link is the simplest and yet meaningful [object](https://en.wikipedia.org/wiki/Object_(computer_science)) or [unit](https://en.wikipedia.org/wiki/Unit) of data/information/knowledge/meaning that can be used to describe any possible data structure. Links Platform currently supports two [types](https://en.wikipedia.org/wiki/Type_system) of Link. The [double](https://en.wikipedia.org/wiki/Double) ([pair](https://en.wikipedia.org/wiki/Pair)) link is an object with source and target [properties](https://en.wikipedia.org/wiki/Property_(programming)), so there is a starting point (source) and ending point (target), and also direction from source to target. The [triple](https://en.wikipedia.org/wiki/Triplet) ([tuple](https://en.wikipedia.org/wiki/Tuple)) link is an [object](https://en.wikipedia.org/wiki/Object_(computer_science)) with source, linker and target [properties](https://en.wikipedia.org/wiki/Property_(programming)). It is similar to [double](https://en.wikipedia.org/wiki/Double) ([pair](https://en.wikipedia.org/wiki/Pair)) link, because it has source, target and direction, but there is an additional [property](https://en.wikipedia.org/wiki/Property_(programming)) - linker, which answers a question "How source and target are [connected](https://en.wikipedia.org/wiki/Connection)?". Linker can be interpreted as [verb](https://en.wikipedia.org/wiki/Verb), [action](https://en.wikipedia.org/wiki/Action_(philosophy)), [type](https://en.wikipedia.org/wiki/Type_system), [category](https://en.wikipedia.org/wiki/Category_theory), [predicate](https://en.wikipedia.org/wiki/Predicate), [transition](https://en.wikipedia.org/wiki/Transition_system), [algorithm](https://en.wikipedia.org/wiki/Algorithm) or virtually anything that can describe the [connection](https://en.wikipedia.org/wiki/Connection). All [properties](https://en.wikipedia.org/wiki/Property_(programming)) source, linker, and target in both [types](https://en.wikipedia.org/wiki/Type_system) of link are [references](https://en.wikipedia.org/wiki/Reference_(computer_science)) to other links. That means links describe themselves [recursively](https://en.wikipedia.org/wiki/Recursion_(computer_science)), and this structure is similar to [fractal](https://en.wikipedia.org/wiki/Fractal) in that sense. It is also possible to have a linking [sequence](https://en.wikipedia.org/wiki/Sequence) as a link (not limited to 2 or 3 [elements](https://en.wikipedia.org/wiki/Element_(category_theory))) like the [List](https://en.wikipedia.org/wiki/Linked_list) in [Lisp](https://en.wikipedia.org/wiki/Lisp_(programming_language)). Still it is possible to store [sequences](https://en.wikipedia.org/wiki/Sequence) using [double](https://en.wikipedia.org/wiki/Double) and [triple](https://en.wikipedia.org/wiki/Triplet) links, therefore it is not the highest priority to implement variable length links.

![white regular & directed links with coloured 8 elements sequence structure, black typed link with coloured 8 elements sequence structure](https://raw.githubusercontent.com/LinksPlatform/Documentation/master/doc/Intro/12.png "white regular & directed links with coloured 8 elements sequence structure, black typed link with coloured 8 elements sequence structure")

## How can I use it?
 * At the moment LinksPlatform can be used as a knowledge storage system. It means that it can store any knowledge or data in a way what is convenient for any later computation using the data. In its abilities, it is similar to Turing Machine's tape, but instead of ones and zeros, it uses links as data units.

## Where are the examples?
 * https://github.com/linksplatform/Examples.Doublets.CRUD.DotNet (basic C# CRUD example for Doublets)
 * https://github.com/linksplatform/Data.Triplets.Kernel (portable Kernel example for Triplets) 
 * https://github.com/Konard/LinksPlatform/releases/tag/0.0.3 (Server and Terminal example for Windows and Mono)
 * https://github.com/linksplatform/Crawler (Search engine with its web crawler, that stores pages in links storage)
 * https://github.com/Konard/LinksPlatform/tree/master/Platform/Platform.Examples (Many small usage examples)
 * [GraphQL server that uses Doublets as the database behind the universal API](https://github.com/linksplatform/Data.Doublets.GraphQL)
 * [GitHub bot that uses Doublets as the dababase for file templates](https://github.com/linksplatform/Bot)
 * [JSON to Doublets importer and Doublets to JSON exporter](https://github.com/linksplatform/Data.Doublets.Json)
 * [XML to Doublets importer and Doublets to XML exporter](https://github.com/linksplatform/Data.Doublets.Xml)

## Where is the [API](https://en.wikipedia.org/wiki/Application_programming_interface) description?
*   Interface [ILinks\<TLink, TConstants\>](https://linksplatform.github.io/Data/csharp/api/Platform.Data.ILinks-2.html).
*   Interface [ILinks\<TLink\>](https://linksplatform.github.io/Data.Doublets/csharp/api/Platform.Data.Doublets.ILinks-1.html).

## How much memory [Links](https://github.com/Konard/LinksPlatform) uses?
 * It is 64-[bit](https://en.wikipedia.org/wiki/Bit) era nowadays, so [Links](https://github.com/Konard/LinksPlatform) uses 8 [bytes](https://en.wikipedia.org/wiki/Byte) (64-[bit](https://en.wikipedia.org/wiki/Bit)) per [reference](https://en.wikipedia.org/wiki/Reference_(computer_science)). [Triple](https://en.wikipedia.org/wiki/Triplet) ([tuple](https://en.wikipedia.org/wiki/Tuple)) link uses 16 [references](https://en.wikipedia.org/wiki/Reference_(computer_science)) with [indexes](https://en.wikipedia.org/wiki/Database_index) (128 [bytes](https://en.wikipedia.org/wiki/Byte)). [Double](https://en.wikipedia.org/wiki/Double) ([pair](https://en.wikipedia.org/wiki/Pair)) link uses 8 [references](https://en.wikipedia.org/wiki/Reference_(computer_science)) with [indexes](https://en.wikipedia.org/wiki/Database_index) (64 [bytes](https://en.wikipedia.org/wiki/Byte)). You can see [the table](https://docs.google.com/spreadsheets/d/1E8FJnV6W2fVa7X6rfHvQEXxpTT5S92vQUuixjKmwyOs) for relation between number of links and number of [bytes](https://en.wikipedia.org/wiki/Byte) required to [store](https://en.wikipedia.org/wiki/Storage_(memory)) these links.

## Where can I find more information about a project?
 * The project started as a development of an original idea by Simon Williams ([The Associative Model of Data](https://web.archive.org/web/20210814063207/https://en.wikipedia.org/wiki/Associative_model_of_data)). And this idea has a detailed description in his [book](https://web.archive.org/web/20181219134621/http://sentences.com/docs/amd.pdf). You can also explore his original implementation of a similar system (the [Sentences](http://www.sentences.com) database).
 * [YouTube Playlist](https://www.youtube.com/playlist?list=PLeYxH0Vd8lovBUZi9BPfYLN1SNSCBoXML) 
 * [VK Group](https://vk.com/linksplatform) 
 * Contact with [developer](https://vk.com/konard) via [VK](https://vk.com/)
 * [Our official Discord server](https://discord.gg/eEXJyjWv5e)