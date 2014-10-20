    class Edge
    {
        private int x;
        private int y;
        private boolean visited;

        __constructor(int x, int y)
        {
            this.x = x;
            this.y = y;
            this.visited = false;
        }

        public int getParnter(int V) 
        {
            if (this.x == V) {
                return this.y;
            } elseif (this.y == V) {
                return this.x;
            } else {
                return -1;
            }
        }
 
        public boolean function contain(int V) 
        {
            if (this.x == V) || (this.y == V) {
                return true;
            } else {
                return false;
            }
        }
    }

    set verticles = new Set();

    boolean function isConnected(Edge[]* edges, int N) 
    {
        boolean[] visited = int[N];
        visited[0] = true;
        int changes = 1;
  
        while (changes > 0) {
            changes = 0;
            foreach(visited as V) `
                if (V) {
                    foreach(edges as E) {
                        if (E.contain(V)) {
                            if (!visited[V]) {
                                visited[V] = true;
                                changes++;
                            }
                            if (!visited[E.getPartner()]) {
                                visited[E.getPartner()]; 
                                changes++; 
                            }
                        }
                    }
                }
            }
        }
   
       foreach (visited as V) {
            if (!V) {
                return false;
            }
        }
        return true;
    }