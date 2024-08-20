# Encode and Decode Strings


# 105 Construct Binary Tree From Preorder And Inorder Traversal

`Medium`, `Hash Table`, `Binary Tree`

Given two integer arrays `preorder` and `inorder`, 

where preorder is the preorder traversal of a binary tree, 

and inorder is the inorder traversal of the same tree

construct and return the *binary tree*

1.  input: preorder = [3,9,20,15,7], inorder = [9,3,15,20,7]
 output = [3,9,20,null,null,15,7]

- input: s = "rat", t = "car"
- Output: false


# 242 Valid Anagram
`easy`, `Hash Table`, `Sorting`

Given two lowercase Enblish strings `s` and `t`, 

Return `true` if `t` is an anagram of `s`, and `false` otherwise.

ANAGRAM is a word of phrase formed by rearranging the letters of different word or phase,

typically using all the original letters exactly ONCE. 

## Example
1. `input`: s = "anagram", t = "nagram"
`output`: true

2. `input`: s = "rat", t = "car"
`Output`: false

## << 연산자
- 비트 왼쪽 shit 연산자: 지정된 비트 수 만큼 왼쪽으로 이동
- 왼쪽으로 이동 시키는 것은 숫자를 2배 증가시키는 것

## ORD() 함수
- 주어진 문자의 유니코드 포인트(정수 값)을 반환
- ORD('a')는 'a'의 유니코드인 97을 반환

## ord('b')-ord('a')
a가 알파벳 시작 글자니까, 해당 글자가 몇번째 문자인지를 숫자로 표현

#XOR 연산
- ^= 연산자는 비트 단위로 XOR 연산을 수행하여 서로 다르면 1, 같으면 0을 반환
- a = a ^ b는 
- a ^=b와 동일하고, 이때 a 변수에 a XOR b 연산값이 저장되므로 boolean이 된다. 

# 338 Counting Bits
`easy`, `Dynamic Programming`, `Bit Manipulation`

Given an integer `n`, return an array `ans` of length `n+1` such that for each `i`(0 to n),

`ans[i]` is the NUMBER OF 1's in the BINARY Representation of `i`.

## Example
1. `input`: s = "anagram", t = "nagram"
`output` = true

2. `input`: s = "rat", t = "car"
`Output`: false
## What Dynamic Programming?
