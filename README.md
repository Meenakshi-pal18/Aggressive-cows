class Solution {
  public:
  bool cows(vector<int> &stalls,int k,int mid){
   int actual=1;
        int last=stalls[0];
        for(int i=1;i<stalls.size();i++){
            if(stalls[i]-last>=mid){
                actual++;
                last=stalls[i];
            }
        }
        return actual>=k;
  }
    int aggressiveCows(vector<int> &stalls, int k) {
        // code here
       sort(stalls.begin(),stalls.end());
       int low=1;
       int high=*max_element(stalls.begin(),stalls.end());
       int ans=0;
       while(low<=high){
           int mid=low+(high-low)/2;
           
           if(cows(stalls,k,mid)){
               ans=mid;
               low=mid+1;
           }
           else{
               high=mid-1;
           }
       }
       return ans;
    }
};
