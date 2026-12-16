class NumArray {
public:
vector<int>segmentTree;
vector<int>arr;
int n;
    NumArray(vector<int>& nums) {
         n = nums.size();
        arr=nums;
        segmentTree.resize(4*n,0);
        BuildsegmentTree(0,0,n-1,arr,segmentTree);
    }
    void BuildsegmentTree(int i, int l, int r, vector<int>&arr,vector<int>&segmentTree){
        if(l==r){
            segmentTree[i] = arr[l];
            return;
        }
        int mid = (l+r)/2;
        BuildsegmentTree(2*i+1, l, mid,arr,segmentTree);
        BuildsegmentTree(2*i+2,mid+1,r,arr,segmentTree);

        segmentTree[i] = segmentTree[2*i+1] + segmentTree[2*i+2];
    }
    void updatesegmentTree(int i,int l,int r,int idx, int val){
         if(l==r){
            segmentTree[i] = val;
            arr[idx]=val;
            return;

         }
         int mid = (l+r)/2;
       if(idx<=mid){
          updatesegmentTree(2*i+1,l,mid,idx,val);
       }
       else{
         updatesegmentTree(2*i+2,mid+1,r,idx,val);
       }
       segmentTree[i] = segmentTree[2*i+1] + segmentTree[2*i+2];

    }
    void update(int index, int val) {
        updatesegmentTree(0,0,n-1,index,val);
    }
    int query(int start,int end,int i, int l, int r){
         if(l>end || r<start){
            return 0;
         }
         int mid = (l+r)/2;
         if(l>=start && r<=end){
            return segmentTree[i];
         }
         
         return query(start,end,2*i+1,l,mid) + query(start,end,2*i+2,mid+1,r);

    }
    int sumRange(int left, int right) {
        return query(left,right,0,0,n-1);
    }
};

/**
 * Your NumArray object will be instantiated and called as such:
 * NumArray* obj = new NumArray(nums);
 * obj->update(index,val);
 * int param_2 = obj->sumRange(left,right);
 */
