#include <algorithm>
#include <iostream>
#include <queue>
#include <stdexcept>
#include <utility>

struct TreeNode {
    int data;
    TreeNode* left;
    TreeNode* right;

    explicit TreeNode(int val) : data(val), left(nullptr), right(nullptr) {}
};


int countNodes(TreeNode* root) {
    if (root == nullptr) {
        return 0;
    }
    return 1 + countNodes(root->left) + countNodes(root->right);
}


int treeHeight(TreeNode* root) {
    if (root == nullptr) {
        return 0;
    }
    return 1 + std::max(treeHeight(root->left), treeHeight(root->right));
}


int countLeaves(TreeNode* root) {
    if (root == nullptr) {
        return 0;
    }
    if (root->left == nullptr && root->right == nullptr) {
        return 1;
    }
    return countLeaves(root->left) + countLeaves(root->right);
}


void preorder(TreeNode* root) {
    if (root == nullptr) return;
    std::cout << root->data << " ";
    preorder(root->left);
    preorder(root->right);
}

void inorder(TreeNode* root) {
    if (root == nullptr) return;
    inorder(root->left);
    std::cout << root->data << " ";
    inorder(root->right);
}

void postorder(TreeNode* root) {
    if (root == nullptr) return;
    postorder(root->left);
    postorder(root->right);
    std::cout << root->data << " ";
}

// 5. Обход в ширину (по уровням)
void levelOrder(TreeNode* root) {
    if (root == nullptr) return;

    std::queue<TreeNode*> q;
    q.push(root);

    while (!q.empty()) {
        TreeNode* current = q.front();
        q.pop();
        std::cout << current->data << " ";

        if (current->left != nullptr) {
            q.push(current->left);
        }
        if (current->right != nullptr) {
            q.push(current->right);
        }
    }
}


int sumNodes(TreeNode* root) {
    if (root == nullptr) {
        return 0;
    }
    return root->data + sumNodes(root->left) + sumNodes(root->right);
}


int findMax(TreeNode* root) {
    if (root == nullptr) {
        throw std::invalid_argument("Tree is empty");
    }
    int res = root->data;
    if (root->left != nullptr) {
        res = std::max(res, findMax(root->left));
    }
    if (root->right != nullptr) {
        res = std::max(res, findMax(root->right));
    }
    return res;
}

int findMin(TreeNode* root) {
    if (root == nullptr) {
        throw std::invalid_argument("Tree is empty");
    }
    int res = root->data;
    if (root->left != nullptr) {
        res = std::min(res, findMin(root->left));
    }
    if (root->right != nullptr) {
        res = std::min(res, findMin(root->right));
    }
    return res;
}


bool areIdentical(TreeNode* tree1, TreeNode* tree2) {
    if (tree1 == nullptr && tree2 == nullptr) {
        return true;
    }
    if (tree1 == nullptr || tree2 == nullptr) {
        return false;
    }
    return (tree1->data == tree2->data) &&
           areIdentical(tree1->left, tree2->left) &&
           areIdentical(tree1->right, tree2->right);
}


int countNodesAtDepth(TreeNode* root, int k) {
    if (root == nullptr || k <= 0) {
        return 0;
    }
    if (k == 1) {
        return 1;
    }
    return countNodesAtDepth(root->left, k - 1) + countNodesAtDepth(root->right, k - 1);
}


void mirrorTree(TreeNode* root) {
    if (root == nullptr) {
        return;
    }
    std::swap(root->left, root->right);
    mirrorTree(root->left);
    mirrorTree(root->right);
}

