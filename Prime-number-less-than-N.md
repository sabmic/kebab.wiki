This function returns array of prime numbers less or equals to N.

    int[] function primeNumberLessThanN(int n) 
    {
        int[] result = new int[n];
        int counter = 0;
        int pom = 0;
        for (int i=2; i<=n; i++) {    
            if (i == 2) {
                result[counter] = i;
                counter++;   
            } elseif (i == 3) {
                result[counter] = i;
                counter++;
            } else {
                pom = 0;
                for (int j=3; j < i; j++) {
                    if (i % j == 0) {
                    pom++;
                } 
            }
            if (pom == 0) {
                result[counter] = i;
                counter++;
            }      
        }
    }
