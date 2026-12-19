#include <algorithm>
#include <iostream>
#include <map>
#include <string>
#include <utility>
#include <vector>


int firstUniqueChar(const std::string& s) {
    std::map<char, int> freq;
    for (size_t i = 0; i < s.size(); ++i) {
        ++freq[s[i]];
    }
    for (size_t i = 0; i < s.size(); ++i) {
        if (freq[s[i]] == 1) {
            return static_cast<int>(i);
        }
    }
    return -1;
}


std::vector<std::vector<std::string> > groupAnagrams(const std::vector<std::string>& words) {
    std::map<std::string, std::vector<std::string> > groups;
    for (size_t i = 0; i < words.size(); ++i) {
        std::string key = words[i];
        std::sort(key.begin(), key.end());
        groups[key].push_back(words[i]);
    }

    std::vector<std::vector<std::string> > result;
    result.reserve(groups.size());
    for (std::map<std::string, std::vector<std::string> >::iterator it = groups.begin();
         it != groups.end(); ++it) {
        result.push_back(it->second);
    }
    return result;
}


std::vector<int> topKFrequent(const std::vector<int>& nums, int k) {
    if (k <= 0 || nums.empty()) {
        return std::vector<int>();
    }

    std::map<int, int> freq;
    for (size_t i = 0; i < nums.size(); ++i) {
        ++freq[nums[i]];
    }

    std::vector<std::pair<int, int> > items;
    items.reserve(freq.size());
    for (std::map<int, int>::const_iterator it = freq.begin(); it != freq.end(); ++it) {
        items.push_back(std::make_pair(it->second, it->first));
    }

    std::sort(items.begin(), items.end(),
              [](const std::pair<int, int>& a, const std::pair<int, int>& b) {
                  if (a.first != b.first) {
                      return a.first > b.first;
                  }
                  return a.second < b.second;
              });

    size_t limit = static_cast<size_t>(k);
    if (items.size() < limit) {
        limit = items.size();
    }

    std::vector<int> result;
    result.reserve(limit);
    for (size_t i = 0; i < limit; ++i) {
        result.push_back(items[i].second);
    }
    return result;
}


bool isIsomorphic(const std::string& s, const std::string& t) {
    if (s.size() != t.size()) {
        return false;
    }

    std::map<char, char> sToT;
    std::map<char, char> tToS;

    for (size_t i = 0; i < s.size(); ++i) {
        char cs = s[i];
        char ct = t[i];

        std::map<char, char>::const_iterator it1 = sToT.find(cs);
        std::map<char, char>::const_iterator it2 = tToS.find(ct);

        if (it1 != sToT.end() && it1->second != ct) {
            return false;
        }
        if (it2 != tToS.end() && it2->second != cs) {
            return false;
        }

        sToT[cs] = ct;
        tToS[ct] = cs;
    }

    return true;
}

int main() {
   
    std::cout << "4. firstUniqueChar(\"leetcode\"): " << firstUniqueChar("leetcode") << "\n";
    std::cout << "   firstUniqueChar(\"loveleetcode\"): " << firstUniqueChar("loveleetcode") << "\n";

   
    std::vector<std::string> words;
    words.push_back("eat");
    words.push_back("tea");
    words.push_back("tan");
    words.push_back("ate");
    words.push_back("nat");
    words.push_back("bat");

    std::vector<std::vector<std::string> > groups = groupAnagrams(words);
    std::cout << "5. groupAnagrams:\n";
    for (size_t i = 0; i < groups.size(); ++i) {
        std::cout << "   [ ";
        for (size_t j = 0; j < groups[i].size(); ++j) {
            std::cout << groups[i][j] << " ";
        }
        std::cout << "]\n";
    }

   
    std::vector<int> nums;
    nums.push_back(1);
    nums.push_back(1);
    nums.push_back(1);
    nums.push_back(2);
    nums.push_back(2);
    nums.push_back(3);

    std::vector<int> top2 = topKFrequent(nums, 2);
    std::cout << "6. topKFrequent (k=2): ";
    for (size_t i = 0; i < top2.size(); ++i) {
        std::cout << top2[i] << " ";
    }
    std::cout << "\n";

    
    std::cout << "7. isIsomorphic(\"egg\", \"add\"): " << std::boolalpha << isIsomorphic("egg", "add") << "\n";
    std::cout << "   isIsomorphic(\"foo\", \"bar\"): " << isIsomorphic("foo", "bar") << "\n";
    std::cout << "   isIsomorphic(\"paper\", \"title\"): " << isIsomorphic("paper", "title") << "\n";

    return 0;
}
