# Node Structure

Structure Node:
    key
    left
    right
    height


### Height

Function HEIGHT(node):
    If node is NULL:
        return 0
    return node.height

---

### Balance Factor

Function BALANCE(node):
    return HEIGHT(node.left) - HEIGHT(node.right)

---

## Rotations

### Right Rotation

Function RIGHT_ROTATE(y):
    x = y.left
    T = x.right

    x.right = y
    y.left = T

    Update y.height
    Update x.height

    return x

---

### Left Rotation

Function LEFT_ROTATE(x):
    y = x.right
    T = y.left

    y.left = x
    x.right = T

    Update x.height
    Update y.height

    return y

---

## Insertion

Function INSERT(node, key):

    If node is NULL:
        return new Node(key)

    If key < node.key:
        node.left = INSERT(node.left, key)
    Else if key > node.key:
        node.right = INSERT(node.right, key)
    Else:
        return node

    Update node.height

    balance = BALANCE(node)

    If balance > 1 AND key < node.left.key:
        return RIGHT_ROTATE(node)

    If balance < -1 AND key > node.right.key:
        return LEFT_ROTATE(node)

    If balance > 1 AND key > node.left.key:
        node.left = LEFT_ROTATE(node.left)
        return RIGHT_ROTATE(node)

    If balance < -1 AND key < node.right.key:
        node.right = RIGHT_ROTATE(node.right)
        return LEFT_ROTATE(node)

    return node

---

## Search

Function SEARCH(node, key):

    If node is NULL OR node.key == key:
        return node

    If key < node.key:
        return SEARCH(node.left, key)
    Else:
        return SEARCH(node.right, key)

---

## Deletion

Function DELETE(node, key):

    If node is NULL:
        return node

    If key < node.key:
        node.left = DELETE(node.left, key)
    Else if key > node.key:
        node.right = DELETE(node.right, key)
    Else:
        If node has no left child:
            return node.right
        If node has no right child:
            return node.left

        temp = MIN_VALUE_NODE(node.right)
        node.key = temp.key
        node.right = DELETE(node.right, temp.key)

    Update node.height

    balance = BALANCE(node)

    If balance > 1 AND BALANCE(node.left) >= 0:
        return RIGHT_ROTATE(node)

    If balance > 1 AND BALANCE(node.left) < 0:
        node.left = LEFT_ROTATE(node.left)
        return RIGHT_ROTATE(node)

    If balance < -1 AND BALANCE(node.right) <= 0:
        return LEFT_ROTATE(node)

    If balance < -1 AND BALANCE(node.right) > 0:
        node.right = RIGHT_ROTATE(node.right)
        return LEFT_ROTATE(node)

    return node
