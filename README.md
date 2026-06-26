# SetOperations
This is a coding project that is related to discrete structures also known as discrete mathematics. A set is a unordered collection of distinct objects, called elements or members. Sets form the foundational building block for logic, relations, functions, and graph theories.

package setOperations;

import java.util.*;


public class SetOperations {
	
	public static void main(String[] args) {
		Scanner input = new Scanner(System.in);
		
		System.out.println("Enter set S as comma-separated integers, example: 1, 2, 3");
		Set<Integer> S = readSet(input.nextLine());
		
		System.out.println("Enter set T as comma-separated integers, example: 3, 4, 5");
		Set<Integer> T = readSet(input.nextLine());
		
		System.out.println("Absolute Complement of S: " + absoluteComplement(S));
		System.out.println("Difference (S - T): " + difference(S, T));
		System.out.println("Union (S ∪ T): " + union(S, T));
		System.out.println("Intersection (S ∩ T): " + intersection(S, T));
		System.out.println("Power Set of S: " + powerSet(new ArrayList<>(S)));
		System.out.println("Cartesian Product of S and T: " + cartesianProduct(S, T));
		
		input.close();
	}
	
	public static Set<Integer> readSet(String line) {
		Set<Integer> set = new LinkedHashSet<>();
		
		line = line.replace("{", "").replace("}", "");
		String[] parts = line.split(",");
		
		for (String part : parts) {
			part = part.trim();
			if (!part.isEmpty()) {
set.add(Integer.parseInt(part));
			}
		}
		
		return set;
	}
	
	public static Set<Integer> absoluteComplement(Set<Integer> S) {
		Set<Integer> result = new LinkedHashSet<>();
		
		for (int i = 1; i <= 100; i++) {
			if (!S.contains(i)) {
				result.add(i);
			}
		}
		
		return result;
	}
	
	public static Set<Integer> difference(Set<Integer> S, Set<Integer> T) {
		Set<Integer> result = new LinkedHashSet<>(S);
		result.removeAll(T);
		return result;
	}
	
	public static Set<Integer> union(Set<Integer> S, Set<Integer> T) {
		Set<Integer> result = new LinkedHashSet<>(S);
		result.addAll(T);
		return result;
	}
	
	public static Set<Integer> intersection(Set<Integer> S, Set<Integer> T) {
		Set<Integer> result = new LinkedHashSet<>(S);
		result.retainAll(T);
		return result;
	}
	
	public static List<List<Integer>> powerSet(List<Integer> S) {
		List<List<Integer>> result = new ArrayList<>();
		result.add(new ArrayList<>());
		
		for (int size = 1; size <= S.size(); size++) {
			generateSubsets(S, result, new ArrayList<>(), 0, size);
		}
		
		return result;
	}
	
	public static void generateSubsets(List<Integer> S, List<List<Integer>> result,
			
	List<Integer> current, int start, int size) {
		if (current.size() == size) {
			result.add(new ArrayList<>(current));
			return;
		}
		
		for (int i = start; i < S.size(); i++) {
			current.add(S.get(i));
			generateSubsets(S, result, current, i + 1, size);
			current.remove(current.size() - 1);
		}
	}


public static List<String> cartesianProduct(Set<Integer> S, Set<Integer> T) {
	List<String> result = new ArrayList<>();
	
	for (int s : S) {
		for (int t : T) {
			result.add("(" + s + ", " + t + ")");
		}
	}
	
	return result;
}
		
	}

	
	
			
	
