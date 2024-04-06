package prog3;

public class Tree {

	private TreeNode root;

	public Tree() {
		this.root = null;
	}

	public void add(Integer value) {
		if (this.root == null)
			this.root = new TreeNode(value);
		else
			this.add(this.root, value);
	}

	private void add(TreeNode actual, Integer value) {
		if (actual.getValue() > value) {
			if (actual.getLeft() == null) {
				TreeNode temp = new TreeNode(value);
				actual.setLeft(temp);
			} else {
				add(actual.getLeft(), value);
			}
		} else if (actual.getValue() < value) {
			if (actual.getRight() == null) {
				TreeNode temp = new TreeNode(value);
				actual.setRight(temp);
			} else {
				add(actual.getRight(), value);
			}
		}
	}
	public int getRoot() {
		if(this.root!=null)
			return this.root.getValue();
		else
		return 0;
	}
	public TreeNode getR() {
		return this.root;
	}
	public boolean hasElem2(Integer value) {
		return hasElem2(value,this.root);
	}
	private boolean hasElem2(Integer value, TreeNode n) {
		if( n == null) {
			return false;
		}else if(n.getValue().equals(value)) {
			return true;
		}else if(n.getValue()>value){
			return hasElem2(value, n.getLeft());
		}else {
			return hasElem2(value, n.getRight());
		}
	}	
              public boolean isEmpty() {
		return this.getR()==null;
	}
}
//
package prog3;

public class TreeNode {

	private Integer value;
	private TreeNode left;
	private TreeNode right;

	public TreeNode(Integer value) {
		this.value = value;
		this.left = null;
		this.right = null;
	}

	public TreeNode getLeft() {
		return left;
	}

	public void setLeft(TreeNode left) {
		this.left = left;
	}

	public TreeNode getRight() {
		return right;
	}

	public void setRight(TreeNode right) {
		this.right = right;
	}

	public Integer getValue() {
		return value;
	}

	public boolean hasElem(Integer value) {
		if (this.getValue().equals(value)) {
			return true;
			
		} else {
			
			if (this.getValue() < value) {
				if (this.right != null) {
					return this.right.hasElem(value);
					
				} else {
					return false;
				}
			} else {
				if (this.left != null) {
					return this.left.hasElem(value);
				} else {
					return false;
				}
			}
		}
	}

	public void printInOrder(TreeNode root) {
		if (root == null) {
			return;
		}	
		System.out.print("/");
		System.out.print(root.value + " ");
		printInOrder(root.left);
		System.out.print("/");
		printInOrder(root.right);
		System.out.print("/");
	}

}
// MAIN
package prog3;

public class Ejecutable {
	public static void main(String[] args) {
	Tree l1 = new Tree();
		l1.add(4);	
		l1.add(3);
		l1.add(2);
		l1.add(8);
		l1.add(10);
		l1.add(6);
		l1.add(12);
		
		System.out.println("arbol binario : ");
		
		l1.getR().printInOrder(l1.getR());
		System.out.println();
		
		System.out.println(" la raiz es " + l1.getRoot());
		
		System.out.println("Este valor existe en el arbol? : " + l1.getR().hasElem(7));
	}	
}
