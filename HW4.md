Lab Exercises 8

1. You would like to make the word size smaller in a blastp search (in order to make the search more sensitive). What is the blastp command line flag to use for that? *Please return the flag* (1 point)

2. Here is the cow gene for cornulin:
~~~
>NM_001191303
MPQLLRNINGIIEAFRRYARMEGDCAVLERGELKRLLEKEFADV                   IVKPHDPATVDEVLRLLDEDDTGTVEFKEFLVLVFKVAQACFETLSEGPEGVCGSQES                    GRGAPAATQEPGAGQRSSTAVGRPGNRQGPAGSSDSQSEQASRGPGGPGPQTQGQDIS                   CAQVSHQDRQSESQRQEGVSQSTQARGHVEQAQRMREDKSSQTRERGTERQLQASNQD                   RAHQTSETITGTITQTRTSATQAVEQDRSHQTGSASTHTSTQPRESTRGTETHSQDGN                    QTSQVVTGGHVQAETRPQTQIHTHTTEQDRSHQTGSTSTQPQESTRGSTRGTETHSQD                   RYQTRQVVTGGHIQTQGGAPQAMEQDRGQITRHTGAGEQGQPQRQSGSSQRQTQVSNC                    EAGETVLGGQAQTGASTVTGRQDRSSTHPPSSATGGQGERDPTVVHQEWVDDHTRETV                    IRRQDQGSLHASVPSAQGREAAPPDGKRGLTARGLYSYFKSSKP 
~~~
Please place this sequence in a file and use blastp to compare it to the same human database we used in the lesson: human.1.protein.faa. Don't worry about specifying any additional flags such as evalue; run blastp with the query, database and out flags only. What is the best hit returned and what is the e-value associated with that hit? (2 points)

3. Calculate the N50 for an assembly given that it has 7 contigs of length: (1 point) *Please give a number*

	1, 1, 3, 5, 10, 20, 26
	
	
4. Say you wrote a function that adds two numbers called `add_two_numbers` and the function takes two arguments. Write an assertion statement that would check if the function is working correctly (1 point). *Please provide one line of code*
	
5. What does this code output using a version of python 2?  What does that same code output using a version of python 3? (Please return a number for each question). (1 point) *Please return a number*
~~~
		def get_gc_content(dna):
    		length = len(dna)
    		a_count = dna.count('G')
    		t_count = dna.count('C')
    		at_content = (g_count + c_count) / length
    		return at_content
    	print(str(get_at_content("ACCGGTTAAGGATGC")))
~~~

6. What is the line you should add to the code to make the python 2 version match the python 3 version? (1 point) *Please provide one line of code*

7. Change that code to output a number with only 2 decimal places.(1 point) *Please provide the altered code*

8. Make a function called "convert_dna_to_rna" that accepts a DNA sequence in an argument called "dna". The function should return the corresponding RNA sequence, ie, all T's are converted to U's.  (2 points) *Please return code of ~3-4 lines, just the function*

(Hint: look at functions we learned during the very first python lesson, the ones that manipulate strings.)


	
##### EC A (2 points)
Take this list of restriction enzyme cut sites and dna sequence 
~~~
res = ["GAATTC", "CTGCAG", "GAAGA"]
dna = "CGCGTTTGCTGCAGCAATCAGCCCTGATTTCTCCATTGTTTCCTGTCAGTGGACTTATATTTCCCATCTTTATCGAAGAATGGACTGAACAAAAGCATCGAAAAATTCACTCTGGCTATTCCCAAATCGGTTGACTATAGCAAGAATTCCGGTATCAGCTCCACTTGT"
~~~

Write a loop that iterates over the list, and prints the index of the RE cut site if it exists in the dna sequence (see first lesson, where we learned how to find substrings in a larger string). If it does find the RE cut site, print it, if not, print -1.



###### EC B (3 points)
Loops can exist inside of python functions. Try to write a function that:
- takes as the first argument a dna sequence and as a second argument a list of restriction enzymes
- for each restriction enzyme in the list, check if it exists in the dna sequence and print the index if it does

So essentially, take the code from EC A and put it inside a function. (Yes, its a function that prints stuff and doesn't return anything - this is usually not a great way to write a function as we learned in the lesson, but will suffice for practice for right now).

Your code should look like this:
~~~
<your function named get_re_indices goes here>
	
res = ["GAATTC", "CTGCAG", "GAAGA"]
dna = "CGCGTTTGCAATCAGCCCTGATTTCTCCATTGTTTCCTGTCAGTGGACTTATATTTCCCATCTTTATCGAAGAATGGACTGAACAAAAGCATCGAAAAATTCACTCTGGCTATTCCCAAATCGGTTGACTATAGCAAGAATTCCGGTATCAGCTCCACTTGT"

get_re_indices(dna, res)
~~~
When you run it, it should print
~~~
137
-1
68
~~~