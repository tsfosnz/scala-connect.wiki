## Structure..

The question is, what is the functional and efficient structure of app?

I don't have experience with ROR, or any Java Web framework, the idea behind current structure is coming from some reading, e.g. ROR document, etc. In ROR, it had a full functional migration system for its Active Record modal, and I like it. But in Slick, I didn't see it support DDL like ```ALTER``` at code (it certainly support it at plain SQL).

Java had very mature OO style guide, like Java Bean or something, people often mention POJOs. I often see some one write java code with many ```abstract class``` and ```interface```, and then some ```NnnnnMmmmmImpl`` for implementation, just don't know why. So they looks too much for me. Java Bean Specification do have its purpose, I never had time to read it yet, one thing I remembered some one told me about, is about serialization/deserialization, so it required Object confirmed to it.

So the structure of current app, just an primary thought, should keep thinking of it, and change it until it's well recognized by industrial specification. 

## Migration

The idea of migration, is to migrate the data easily, or seed, to generate data in the system, it's like a SQL installer. The idea appeared in ROR first, and the is to have many different version of the database schema, and then by using the command line to migrate the database from one to another. It's more like, installer, and upgrade as well. For example, if the application have the version 1.0.0, and then at the version 2, it required to add more table, or change some column, then the migration will do this job by code.

So the question is about the, from version 1 to version 2, in Play, to ... 

> http://edgeguides.rubyonrails.org/active_record_migrations.html

## Test

> Test

> https://en.wikipedia.org/wiki/Database_testing

> https://en.wikipedia.org/wiki/Test_fixture 