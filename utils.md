### utils 

- useCombinedRefs = (...refs) <br>creates a ref internally named TargetRef and assigns passed refs to it <br> -> ref.current = TargetRef <br> -> ref which shall be used inside component can be forwarded to parent in React.forwardRef (additional InputRefInner should be not necessary?! istead use CombinedRef?)<br> -> usage: const InputRefCombined = useCombinedRefs(inputRef, InputRefInner); 
