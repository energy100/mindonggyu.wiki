-------------------------------------------------------------------------------------------------
Data Structure project Report

Major 		 BiosystemMedicalScience
Student No  	 2013250342
Name 	 	 민동규
-------------------------------------------------------------------------------------------------

What data structure you chose and why

0. Read data files
(list기반)
각각의 txt파일을 읽어, lines라는 list에 추가한 후 len(lines)의 길이를 데이터 단위당 행 수로 나누어 계산. 

1.display statistics
(list기반)
Average number : Friend관계의 개수 / 트윗 수를 user의 개수로 나눈 후 2로 나누어 계산(쌍방이므로).
  Minimum / maximum friends: 최소 / 최댓값을 key값으로 정해둔 후, 새로운 값이 나올때마다 비교하여 최소값보다 작을경우 / 최대값보다 클경우 교체해준다.


2&3. Top 5 most tweeted words / users
 (list, dictionary기반)
txt파일의 데이터 중 필요한 정보만(word, user) list에 넣은 후, dictionary를 활용하여 숫자를 추가, sorting했다. 

4. Find users who tweeted a word (e.g., ’연세대’)
(두개의 list를 활용)
word와 user에 대해 각각 list를 생성한 후 특정 word를 찾고, 그 word와 같은 원소번호를 가진 user를 print.

5. Find all people who are friends of the above users
(두개의 list를 활용)
friend.txt의 유저값(i = 3n : n>=0) 과 4번에서 구한 user값이 같으면 해당 element의 친구값(j=3n+1 : n>=0)을 모두 print

6. Delete all mentions of a word
(두개의 list를 활용)
input word와 같은 word값을 word.txt에서 read한 line에서 원소번호를 찾고 이에 해당하는 데이터(유저이름, 날짜)를 None으로 치환시킨다.

7. Delete all users who mentioned a word
(두개의 list를 활용)
input word와 같은 word값을 word.txt에서 read한 line에서 원소번호를 찾는다. 그리고 이에 해당하는 데이터(유저이름, 날짜)를 None으로 치환시킨 함수 lines를 만든다. Word.txt에 write를 통해 변경된 lines를 print시킨다.
해당 유저이름을 friend에서 찾은 후(list2개활용), 해당 자료들을 None으로 치환시킨 리스트 lines를 만든다.. Friend.txt에 write를 통해 변경된 lines를 print시킨다.

8. Find strongly connected components
- 실패
9. Find shortest path from a given user
-실패




∗ What is your expected performance

O(n) = 0, 1, 2, 3, 4, 6
O(n^2) = 5, 7
으로 예상된다.
8,9번을 제외하고는 정상작동한다.

∗ How would you improve the system in the future 

마케팅분야에서 유용하게 활용할 수 있을 것으로 보인다.
SNS에 좋아요(혹은 리트윗)를 많이 받는 게시물이 포함하고 있는 단어를 통해 소비자들이 선호하는 게시물에 대해 파악하고 활용할 수 있다.
또한 현재 나라별, 국가별로 다뤄지고 있는 이슈가 무엇인지, 나이대별 트렌드는 무엇인지 파악하여 긴밀하게 대처할 수 있다.
자사의 제품과 함께 게시된 단어를 분석하여, 현재 제품/서비스에 대한 소비자들의 평가를 정량적으로 확인할 수 있다.


