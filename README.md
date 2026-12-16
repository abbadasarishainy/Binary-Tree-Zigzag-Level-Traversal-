# Binary-Tree-Zigzag-Level-Traversal
Binary Tree Zigzag Level Traversal 
class Solution(object):
    def zigzagLevelOrder(self, root):
        if not root:
            return []
        res = []
        q = [root]
        left_to_right = True
        while q:
            level = []
            nxt = []
            for node in q:
                level.append(node.val)
                if node.left:
                    nxt.append(node.left)
                if node.right:
                    nxt.append(node.right)
            if not left_to_right:
                level.reverse()
            res.append(level)
            q = nxt
            left_to_right = not left_to_right
        return res