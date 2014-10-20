This is an example of the implementation of Quicksort algorithm in KeBab language.

    function Quicksort(int[]* A, int first, int last) 
    {
        if (last > first) {
            int i = first;
            int j = last + 1;
            int pivot = A[first];
            do {
                do {
                    i++;
                } while A[i] >= pivot;
                do {
                    j--;
                } while A[j] <= pivot;
                if (i < j) {
                    int pom = A[j];
                    A[j] = A[i];
                    A[i] = pom;
                }
            } while (i >= j);
            int pom2 = A[first];
            A[first] = A[j];
            A[j] = pom2;
            Quicksort(A, first, j - 1);
            Quicksort(A, j + 1, last);
        }
    }