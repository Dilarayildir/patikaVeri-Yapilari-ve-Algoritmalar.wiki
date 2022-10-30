# Insertion Sort Projesi

## 1- Yukarı verilen dizinin sort türüne göre aşamalarını yazınız.

 [22,27,16,2,18,6]
 22|,27,16,2,18,6
 22,27|,16,2,18,6
 22,16,27|,2,18,6
 16,22,27|,2,18,6
 16,22,2,27|,18,6
 16,2,22,27|,18,6
 2,16,22,27|,18,6
 2,16,22,18,27|,6
 2,16,18,22,27|,6
 2,16,18,22,6,27|
 2,16,18,6,22,27|
 2,16,6,18,22,27|
 2,6,16,18,22,27|

## 2- Big-O gösterimini yazınız.

 O(N^2)

## 3- Time Complexity: Average case: Aradığımız sayının ortada olması,Worst case: Aradığımız sayının sonda olması, Best case: Aradığımız sayının dizinin en başında olması. 
## Dizi sıralandıktan sonra 18 sayısı hangi case kapsamına girer? Yazınız.

Insertion Sort türüne göreyaptığımız sıralamada 18 sayısı başta ya da sonda değildir bu nedenle Avarage Case kapsamına girer.

## 4-[7,3,5,8,2,9,4,15,6] dizisinin Insertion Sort'a göre ilk 4 adımını yazınız.

7|,3,5,8,2,9,4,15,6
3,7|,5,8,2,9,4,14,6
3,5,7|,8,2,9,4,14,6
3,5,7,8|,2,9,4,14,6

# Merge Sort Projesi

# SORU: [16,21,11,8,12,22] Merge Sort

# Yukarıdaki dizinin sort türüne göre aşamalarını yazınız.

 	[16,21,11,8,12,22]                  		
   [16,21,11]             [8,12,22]       	
  [16]    [21,11]        [8]    [12,22]     	
 [16]   [21] [11]       [8]   [12] [22]    
  [16]    [11,21]        [8]    [12,22]     	
   [11,16,21]              [8,12,22]        	
            [8,11,12,16,21,22]

## Big-O gösterimini yazınız.

 O(n.logn)

# Binary Search Tree Projesi

## [7, 5, 1, 8, 3, 6, 0, 9, 4, 2] dizisinin Binary-Search-Tree aşamalarını yazınız.

## Örnek: root x'dir. root'un sağından y bulunur. Solunda z bulunur vb.

			7
                       / \
		      5   8
                     / \   \9
		    1   6
	           / \
                  0   3
		       \
                        4
www.patika.dev

