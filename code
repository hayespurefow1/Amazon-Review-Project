#!/bin/bash
# Run in the folder with the two review files and stopwords.txt:  bash run.sh
export LC_ALL=C
# clean the stop word list (remove Windows line ends, blank lines)
tr -d '\r' < stopwords.txt | sed '/^$/d' > stop.txt

# STEP 1: one lowercase word per line
for f in positive negative; do
  sed "s/’/'/g" ${f}_amazon_reviews.txt |
    tr 'A-Z' 'a-z' |
    tr -cs "a-z'" '\n' |
    sed "s/^'*//; s/'*$//; /^$/d" > $f.words
done

# STEP 2: remove stop words, then count frequencies
for f in positive negative; do
  grep -vxFf stop.txt $f.words > $f.filtered
  sort $f.filtered | uniq -c | sort -k1,1nr -k2 > $f.freq
done

# STEP 3: compare the two vocabularies with comm
sort -u positive.filtered > pos_words_sorted.txt
sort -u negative.filtered > neg_words_sorted.txt
comm -23 pos_words_sorted.txt neg_words_sorted.txt > only_positive.txt
comm -13 pos_words_sorted.txt neg_words_sorted.txt > only_negative.txt
comm -12 pos_words_sorted.txt neg_words_sorted.txt > shared.txt
# rank the one-sided words by how often they occur
for p in positive negative; do
  awk 'NR==FNR{a[$1];next} $2 in a' only_$p.txt $p.freq > top_only_$p.txt
done

# STEP 4: bigrams and trigrams from the ORIGINAL words
for f in positive negative; do
  tail -n +2 $f.words > $f.w2     # starts at word 2
  tail -n +3 $f.words > $f.w3     # starts at word 3
  paste -d' ' $f.words $f.w2 | awk 'NF==2' |
    sort | uniq -c | sort -k1,1nr -k2 > $f.bigrams
  paste -d' ' $f.words $f.w2 $f.w3 | awk 'NF==3' |
    sort | uniq -c | sort -k1,1nr -k2 > $f.trigrams
done

# STEP 5: pragmatic features, rate per 1,000 words
count () {   # $1 = label, $2 = pattern
  for f in positive negative; do
    n=$(grep -cxE "$2" $f.words); t=$(wc -l < $f.words)
    awk -v l=$1 -v f=$f -v n=$n -v t=$t \
      'BEGIN{printf "%-12s %-9s %3d %6.1f\n",l,f,n,n*1000/t}'
  done
}
count negation "not|no|never|nor|nothing|cannot|dont|.*n't"
count intensifier "very|really|super|extremely|definitely|totally|absolutely"
count contrast "but|however|although|though|yet|unfortunately"
count first_person "i|i'm|i've|i'd|i'll|me|my|we|our"
count second_person "you|your|you're|you'll|you've"
for f in positive negative; do
  echo "exclamation  $f $(grep -o '!' ${f}_amazon_reviews.txt | wc -l)"
done
