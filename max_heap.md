#include <iostream>
#include <stdexcept>
#include <utility>
#include <vector>

template <typename T>
class MaxHeap {
private:
    std::vector<T> heap;

   
    size_t parent(size_t i) const {
        return (i - 1) / 2;
    }

    size_t leftChild(size_t i) const {
        return 2 * i + 1;
    }

    size_t rightChild(size_t i) const {
        return 2 * i + 2;
    }

    
    void siftUp(size_t i) {
        while (i > 0) {
            size_t p = parent(i);
            if (heap[p] < heap[i]) {
                std::swap(heap[p], heap[i]);
                i = p;
            } else {
                break;
            }
        }
    }

   
    void siftDown(size_t i) {
        size_t n = heap.size();
        while (true) {
            size_t largest = i;
            size_t left = leftChild(i);
            size_t right = rightChild(i);

            if (left < n && heap[largest] < heap[left]) {
                largest = left;
            }
            if (right < n && heap[largest] < heap[right]) {
                largest = right;
            }

            if (largest != i) {
                std::swap(heap[i], heap[largest]);
                i = largest;
            } else {
                break;
            }
        }
    }

public:
    
    MaxHeap() = default;

    
    explicit MaxHeap(const std::vector<T>& data) : heap(data) {
        size_t n = heap.size();
        if (n > 1) {
            for (size_t i = n / 2; i > 0; --i) {
                siftDown(i - 1);
            }
        }
    }

   
    void push(const T& value) {
        heap.push_back(value);
        siftUp(heap.size() - 1);
    }

    
    void pop() {
        if (heap.empty()) {
            throw std::out_of_range("MaxHeap::pop() on empty heap");
        }
        heap[0] = std::move(heap.back());
        heap.pop_back();
        if (!heap.empty()) {
            siftDown(0);
        }
    }

    
    const T& top() const {
        if (heap.empty()) {
            throw std::out_of_range("MaxHeap::top() on empty heap");
        }
        return heap.front();
    }

    size_t size() const {
        return heap.size();
    }

    bool empty() const {
        return heap.empty();
    }

    void clear() {
        heap.clear();
    }

    
    static bool isHeap(const std::vector<T>& data) {
        size_t n = data.size();
        for (size_t i = 0; i < n / 2; ++i) {
            size_t left = 2 * i + 1;
            size_t right = 2 * i + 2;

            if (left < n && data[i] < data[left]) {
                return false;
            }
            if (right < n && data[i] < data[right]) {
                return false;
            }
        }
        return true;
    }
};

int main() {
    MaxHeap<int> heap;
    heap.push(10);
    heap.push(30);
    heap.push(20);
    heap.push(5);

    std::cout << "top: " << heap.top() << ", size: " << heap.size()
              << ", empty: " << std::boolalpha << heap.empty() << "\n";

    heap.pop();
    std::cout << "top after pop: " << heap.top() << ", size: " << heap.size() << "\n";

    std::vector<int> raw = {4, 10, 3, 5, 1};
    MaxHeap<int> built(raw);
    std::cout << "built top: " << built.top() << "\n";

    std::vector<int> validHeap = {50, 30, 20, 10, 5};
    std::vector<int> invalidHeap = {10, 30, 20, 50, 5};
    std::cout << "isHeap(valid): " << MaxHeap<int>::isHeap(validHeap) << "\n";
    std::cout << "isHeap(invalid): " << MaxHeap<int>::isHeap(invalidHeap) << "\n";

    heap.clear();
    std::cout << "empty after clear: " << heap.empty() << "\n";

    return 0;
}
