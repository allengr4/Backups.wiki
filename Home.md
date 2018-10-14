/*
#include <iostream>
#include <map>
#include <cmath>
#include <vector>


using namespace std;

int degen(int pin,int qin){
  int n;
  n=(pin+1)*(qin+1)*(pin+qin+2);
  return n/2;
};


class tpq{
public:
  int p;
  int q;
  int degeneracy;
  int n;
  tpq(int pset, int qset){
  	p = pset;
  	q = qset;
  	n = 1;
  	degeneracy = degen(p,q);
  };
  void print_info(){
  	cout << "pq is: " << p << ", " << q << endl << "degeneracy is: " << degeneracy <<   			endl << "number of times this multiplet appears is: " << n << endl;
  };
  void found_dup(){
  	n+=1;
  };
};

class Total_Product{
public:
  int Index;
  std::map<int, tpq*> Map;
  int p_at_i(int i){
	//cout << "Find p" << endl;
	return Map.at(i) ->p;
  };
  int q_at_i(int i){
	return Map.at(i) ->q;
  };

};

class Tpqmap_inner{
public:
  std::map<int, tpq*> mapi;
  std::map<int, tpq*>::iterator check_dup;
  void Tpqmapinsert(int p, int q){
  	check_dup = mapi.find(q);
  	if (check_dup != mapi.end()){
  		mapi.at(q) ->found_dup();
  	} else {
  		mapi.insert(std::make_pair(q, new tpq(p,q)));
  	}
  };
  tpq* get_object(int q){
  	return mapi.at(q);
  };
};

class Intermediary_Tableaux{
public:
  std::vector<int> Tableaux;
  Intermediary_Tableaux(std::vector<int> T){
	Tableaux = T;
  };
  std::vector<int> a1_loc = {0,0};
  std::vector<int> a2_loc = {0,0};
  std::vector<int> b1_loc = {0,0};
  //returns 1 for true, 0 for false
  int is_valid(){
	if (a2_loc[0] != a1_loc[0]){
		//return 1;
		if (a1_loc[1] < b1_loc[1] || a2_loc[1] < b1_loc[1]){
			return 1;
		} else if ((a1_loc[1]==b1_loc[1]&&a1_loc[0]>b1_loc[0]) ||
		  (a2_loc[1]==b1_loc[1]&&a2_loc[0]>b1_loc[0])){
			return 1;
		} else {
			cout << "b comes before a " << b1_loc[0] << " " << a1_loc[0] << endl;
			return 0;
		};
	} else {
		cout << "a's are in the same collumn " << a2_loc[0] << " " << a1_loc[0] << endl;
		return 0;
	};
  };


  void get_tab(){
	cout << Tableaux[0] << " " << Tableaux[1] << " " << Tableaux[2] << " " << endl;
  };


};


class Intermediary_Map{
public:
  int i = 0;
  std::map<int, Intermediary_Tableaux*> Young_Tableaux;
  std::map<int, tpq*> ReturnTpq;
  void Initialize_Map(std::vector<int> T){
	Young_Tableaux.insert(std::make_pair(0, new Intermediary_Tableaux(T)));
  };
  void add_a1(int a2_check, int b_check){
	int s1, q1, p1, i_check1;
	int k = 1;
	int check;
	s1 = Young_Tableaux.at(0) ->Tableaux[0];
	q1 = Young_Tableaux.at(0) ->Tableaux[1];
	p1 = Young_Tableaux.at(0) ->Tableaux[2];
	std::map<int, int> valid;
	std::vector<int> Add_s = {s1+1, q1-1, p1};
	std::vector<int> Add_q = {s1, q1+1, p1-1};
	std::vector<int> Add_p = {s1, q1, p1+1};
	Young_Tableaux.insert(std::make_pair(1, new Intermediary_Tableaux(Add_s)));
	Young_Tableaux.at(1) ->a1_loc = {s1+1, 3};
	Young_Tableaux.insert(std::make_pair(2, new Intermediary_Tableaux(Add_p)));
	Young_Tableaux.at(2) ->a1_loc = {s1+q1+1, 2};
	Young_Tableaux.insert(std::make_pair(3, new Intermediary_Tableaux(Add_q)));
	Young_Tableaux.at(3) ->a1_loc = {s1+q1+p1+1, 1};
	if (a2_check==0 && b_check==0){
		if (Young_Tableaux.at(1) ->Tableaux[1] >= 0) {
			i+=1;
			ReturnTpq.insert(std::make_pair(i, new tpq(Young_Tableaux.at(1) 				->Tableaux[2], Young_Tableaux.at(1) ->Tableaux[1])));
		};
		if (Young_Tableaux.at(3) ->Tableaux[2] >= 0) {
			i+=1;
			ReturnTpq.insert(std::make_pair(i, new tpq(Young_Tableaux.at(3) 				->Tableaux[2], Young_Tableaux.at(3) ->Tableaux[1])));
		};
		i+=1;
		ReturnTpq.insert(std::make_pair(i, new tpq(Young_Tableaux.at(2) 				->Tableaux[2], Young_Tableaux.at(2) ->Tableaux[1])));
	};

	/*
	Agrees with pen and paper check for 1 and 2 antiquarks. 
	Disagrees with findmults_list, 	which uses (1,0) for the first antiquark and (0,1) for 
	the rest
	*/
	if (a2_check==0 && b_check==1){
		i = 3;
		i_check1 = 0;
		int k2;
		while (k <= i){
			s1 = Young_Tableaux.at(k) ->Tableaux[0];
			q1 = Young_Tableaux.at(k) ->Tableaux[1];
			p1 = Young_Tableaux.at(k) ->Tableaux[2];
			std::vector<int> Add_s = {s1+1, q1-1, p1};
			std::vector<int> Add_q = {s1, q1+1, p1-1};
			Young_Tableaux.insert(std::make_pair(i + 2*(k-1)+1, new 
			  Intermediary_Tableaux(Add_s)));
			Young_Tableaux.at(i+2*(k-1)+1) ->b1_loc = {s1+1, 3};
			Young_Tableaux.at(i+2*(k-1)+1) ->a1_loc = Young_Tableaux.at(k) ->a1_loc;
			valid.insert(std::make_pair(i+2*(k-1)+1, Young_Tableaux.at(i + 
			  2*(k-1)+1)->is_valid()));
			Young_Tableaux.insert(std::make_pair(i+2*(k-1)+2, new 
			  Intermediary_Tableaux(Add_q)));
			Young_Tableaux.at(i+2*(k-1)+2) ->b1_loc = {s1+q1+1, 2};
			Young_Tableaux.at(i+2*(k-1)+2) ->a1_loc = Young_Tableaux.at(k) ->a1_loc;
			valid.insert(std::make_pair(i+2*(k-1)+2, Young_Tableaux.at(i + 
			  2*(k-1)+2)->is_valid()));
			k2 = i+2*(k-1)+2;
			k+=1;
		};
		int Last_run;	
		while (k <= k2) {
			if (valid.at(k) == 1){
				i_check1+=1;
				Young_Tableaux.insert(std::make_pair(k2+i_check1, 
				  Young_Tableaux.at(k)));
				Last_run = k2+i_check1;
			};
			k+=1;
		};
		int n_dup;
		int i_unique = 0;
		while (k <= Last_run){
			n_dup = 0;
			for (int j = 1; k+j <= Last_run; j+=1){
				//This if statement checks every tableaux for duplicates
				if 
				  (
				  (Young_Tableaux.at(k)->Tableaux[0] == 
				  Young_Tableaux.at(k+j)->Tableaux[0]) && 
				  (Young_Tableaux.at(k)->Tableaux[1] == 	
				  Young_Tableaux.at(k+j)->Tableaux[1]) && 
				  (Young_Tableaux.at(k)->Tableaux[2] == 
				  Young_Tableaux.at(k+j)->Tableaux[2]))
				{
					n_dup+=1;
				};
			};
			if (n_dup == 0){
				i_unique+=1;
				Young_Tableaux.insert(std::make_pair(Last_run+i_unique, 
				  Young_Tableaux.at(k)));
			};
			k+=1;
		};
		i = 0;
		k = Last_run +1;
		while (k <= i_unique+Last_run) {
			if (Young_Tableaux.at(k) ->Tableaux[1] >= 0 && 
			  Young_Tableaux.at(k) ->Tableaux[2] >= 0)
			{
				i+=1;
				ReturnTpq.insert(std::make_pair(i, new tpq(Young_Tableaux.at(k) 				  ->Tableaux[2], Young_Tableaux.at(k) ->Tableaux[1])));
			};
			k+=1;
		};
		
	};


	if (a2_check==1){
		int k3;
		i = 3;
		while (k <= 3){
			s1 = Young_Tableaux.at(k) ->Tableaux[0];
			q1 = Young_Tableaux.at(k) ->Tableaux[1];
			p1 = Young_Tableaux.at(k) ->Tableaux[2];
			std::vector<int> Add_s = {s1+1, q1-1, p1};
			std::vector<int> Add_q = {s1, q1+1, p1-1};
			std::vector<int> Add_p = {s1, q1, p1+1};
			Young_Tableaux.insert(std::make_pair(i + 3*(k-1)+1, new 
			  Intermediary_Tableaux(Add_s)));
			Young_Tableaux.at(i + 3*(k-1)+1) ->a2_loc = {s1+1, 3};
			Young_Tableaux.at(i + 3*(k-1)+1) ->a1_loc = Young_Tableaux.at(k)->a1_loc;
			Young_Tableaux.insert(std::make_pair(i + 3*(k-1)+2, new 
			  Intermediary_Tableaux(Add_p)));
			Young_Tableaux.at(i + 3*(k-1)+2) ->a2_loc = {s1+q1+1, 2};
			Young_Tableaux.at(i + 3*(k-1)+2) ->a1_loc = Young_Tableaux.at(k)->a1_loc;
			Young_Tableaux.insert(std::make_pair(i + 3*(k-1)+3, new 
			  Intermediary_Tableaux(Add_q)));
			Young_Tableaux.at(i + 3*(k-1)+3) ->a2_loc = {s1+q1+p1+1, 1};
			Young_Tableaux.at(i + 3*(k-1)+3) ->a1_loc = Young_Tableaux.at(k)->a1_loc;
			//Young_Tableaux.at(i+3*(k-1)+1) ->get_tab();
			//Young_Tableaux.at(i+3*(k-1)+2) ->get_tab();
			//Young_Tableaux.at(i+3*(k-1)+3) ->get_tab();
			k+=1;
			k3 = i + 3*(k-1)+3;
		};
		i_check1 = 0;
		int k2;
		while (k <= k3){
			s1 = Young_Tableaux.at(k) ->Tableaux[0];
			q1 = Young_Tableaux.at(k) ->Tableaux[1];
			p1 = Young_Tableaux.at(k) ->Tableaux[2];
			std::vector<int> Add_s = {s1+1, q1-1, p1};
			std::vector<int> Add_q = {s1, q1+1, p1-1};
			Young_Tableaux.insert(std::make_pair(i + 2*(k-1)+1, new 
			  Intermediary_Tableaux(Add_s)));
			Young_Tableaux.at(i+2*(k-1)+1) ->b1_loc = {s1+1, 3};
			Young_Tableaux.at(i+2*(k-1)+1) ->a2_loc = Young_Tableaux.at(k)->a2_loc;
			Young_Tableaux.at(i+2*(k-1)+1) ->a1_loc = Young_Tableaux.at(k)->a1_loc;
			//Young_Tableaux.at(i+2*(k-1)+1) ->get_tab();
			valid.insert(std::make_pair(i+2*(k-1)+1, Young_Tableaux.at(i + 
			  2*(k-1)+1)->is_valid()));
			Young_Tableaux.insert(std::make_pair(i+2*(k-1)+2, new 
			  Intermediary_Tableaux(Add_q)));
			Young_Tableaux.at(i+2*(k-1)+2) ->b1_loc = {s1+q1+1, 2};
			Young_Tableaux.at(i+2*(k-1)+2) ->a2_loc = Young_Tableaux.at(k)->a2_loc;
			Young_Tableaux.at(i+2*(k-1)+2) ->a1_loc = Young_Tableaux.at(k)->a1_loc;
			//Young_Tableaux.at(i+2*(k-1)+2) ->get_tab();
			valid.insert(std::make_pair(i+2*(k-1)+2, Young_Tableaux.at(i + 
			  2*(k-1)+2)->is_valid()));
			//cout << "initial generation " << k << endl;
			k2 = i+2*(k-1)+2;
			k+=1;
		};
		//cout << "b added" << endl;
		int Last_run;	
		while (k <= k2) {
			if (valid.at(k) == 1){
				i_check1+=1;
				Young_Tableaux.at(k) ->get_tab();
				cout << " accepted" << endl;
				Young_Tableaux.insert(std::make_pair(k2+i_check1, 
				  Young_Tableaux.at(k)));
				Last_run = k2+i_check1;
			} else {
				Young_Tableaux.at(k) ->get_tab();
				cout << " rejected" << endl;
			};
			k+=1;
		};
		//k = 1;
		int n_dup;
		int i_unique = 0;
		//cout << "k " << k << endl;
		//cout << "Last_run " << Last_run << endl;
		while (k <= Last_run){
			n_dup = 0;
			//cout << "initiates checking for duplicates of " << k << endl;
			for (int j = 1; k+j <= Last_run; j+=1){
				//cout << k+j << " index checked" << endl;
				//This if statement checks every tableaux for duplicates
				if 
				  (//(j+i+k+5 != Last_run) &&
				  (Young_Tableaux.at(k)->Tableaux[0] == 
				  Young_Tableaux.at(k+j)->Tableaux[0]) && 
				  (Young_Tableaux.at(k)->Tableaux[1] == 	
				  Young_Tableaux.at(k+j)->Tableaux[1]) && 
				  (Young_Tableaux.at(k)->Tableaux[2] == 
				  Young_Tableaux.at(k+j)->Tableaux[2]))
				{
					n_dup+=1;
					//cout << "found duplicate" << endl;
				};// else { cout << "not duplicate" << endl; };
			};
			if (n_dup == 0){
				i_unique+=1;
				Young_Tableaux.insert(std::make_pair(Last_run+i_unique, 
				  Young_Tableaux.at(k)));
				//cout << "NO DUPLICATES" << endl;
			};
			k+=1;
		};
		i = 0;
		k = Last_run +1;
		//cout << "Check " << k << " to " << Last_run+i_unique << endl;
		while (k <= i_unique+Last_run) {
			//cout << k << endl;
			if (Young_Tableaux.at(k) ->Tableaux[1] >= 0 && 
			  Young_Tableaux.at(k) ->Tableaux[2] >= 0)
			{
				i+=1;
				ReturnTpq.insert(std::make_pair(i, new tpq(Young_Tableaux.at(k) 				  ->Tableaux[2], Young_Tableaux.at(k) ->Tableaux[1])));
				//ReturnTpq.at(i) -> print_info();
			}// else{ cout << "invalid" << endl; };
			k+=1;
		};
		
	};
  };

};


Total_Product Tensor_Product(tpq tpq1, tpq tpq2, Total_Product Output, int Index_start){
  int s1, q1, p1, s2, q2, p2;
  s1=0, s2=0;
  q1 = tpq1.q, p1 = tpq1.p, q2 = tpq2.q, p2 = tpq2.p;
  int j = 1;
  std::vector<int> tpq1_Tableaux = {s1, q1, p1};
  Intermediary_Map Tensor_Map;
  Tensor_Map.Initialize_Map(tpq1_Tableaux);
  //cout << "Runs Tensor_Product" << endl;
  if (p2 == 1 && q2 == 0){
	Tensor_Map.add_a1(0,0);
	for( ; Index_start + j <= Index_start + Tensor_Map.i; j++){
		//cout << Index_start + j << " Index" << endl;
		int p = Tensor_Map.ReturnTpq.at(j) ->p;
		int q = Tensor_Map.ReturnTpq.at(j) ->q;
		Output.Map.insert(std::make_pair(Index_start+j, new tpq(p,q)));
		Output.Index = Index_start+j;
		//cout << Output.p_at_i(Index_start+j) << " Works in product function at index of: " << Index_start+j << endl;
  		//Output.Map.at(Index_start+j) -> print_info();
	};
  };
  if (p2 == 0 && q2 == 1){
	Tensor_Map.add_a1(0,1);
	for( ; Index_start + j <= Index_start + Tensor_Map.i; j++){
		//cout << Index_start + j << " Index" << endl;
		int p = Tensor_Map.ReturnTpq.at(j) ->p;
		int q = Tensor_Map.ReturnTpq.at(j) ->q;
		Output.Map.insert(std::make_pair(Index_start+j, new tpq(p,q)));
		Output.Index = Index_start+j;
		//cout << Output.p_at_i(Index_start+j) << " Works in product function at index of: " << Index_start+j << endl;
  		//Output.Map.at(Index_start+j) -> print_info();
	};
  };
  if (p2 == 1 && q2 == 1){
	Tensor_Map.add_a1(1,1);
	for( ; Index_start + j <= Index_start + Tensor_Map.i; j++){
		//cout << Index_start + j << " Index" << endl;
		int p = Tensor_Map.ReturnTpq.at(j) ->p;
		int q = Tensor_Map.ReturnTpq.at(j) ->q;
		Output.Map.insert(std::make_pair(Index_start+j, new tpq(p,q)));
		Output.Index = Index_start+j;
		//cout << Output.p_at_i(Index_start+j) << " Works in product function at index of: " << Index_start+j << endl;
  		//Output.Map.at(Index_start+j) -> print_info();
	};
  };
  return Output;

};



int main() {
  int A;
  A = 0;
  int p, q;
  int k = 0, k_prev = 0, k_fix = 0, k_Nthindex = 0;
  int N_quark, N_antiquark, N_gluon;
  cout << "Number of quarks:" << endl;
  cin >> N_quark;
  cout << "Number of antiquarks:" << endl;
  cin >> N_antiquark;
  cout << "Number of gluons:" << endl;
  cin >> N_gluon;
  std::map<int, Tpqmap_inner*> Tpqmap_outer;
  std::map<int, Tpqmap_inner*>::iterator check_dup;
  Total_Product All_Products;
  std::map<int, tpq*> Nth_product;
  Nth_product.insert(std::make_pair(k, new tpq(0,0)));
  while (A <= (N_quark+N_antiquark+N_gluon)) {
  	if (N_quark > A) {
		for (int n = 0; n < std::max(k_Nthindex, 1); n+=1){
			All_Products = Tensor_Product(tpq(Nth_product.at(n) ->p,
			  Nth_product.at(n) ->q),tpq(1,0), All_Products, k);
			k = All_Products.Index;
		};
		Nth_product.clear();
		for (int m = 0; m <= k-k_prev-1; m++){
			int p_append, q_append;
			p_append = All_Products.p_at_i(k_fix+m+1);
			q_append = All_Products.q_at_i(k_fix+m+1);
			Nth_product.insert(std::make_pair(m, new tpq(p_append, q_append)));
			k_Nthindex = m+1;
			Nth_product.at(m) -> print_info();
		};
		k_prev = k;
		k_fix = k;
		cout << "quark added" << endl << "--------------------------------" << endl;
	};
  	if (N_antiquark > A) {
		for (int n = 0; n < std::max(k_Nthindex, 1); n+=1){
			All_Products = Tensor_Product(tpq(Nth_product.at(n) ->p,
			  Nth_product.at(n) ->q),tpq(0,1), All_Products, k);
			k = All_Products.Index;
		};
		Nth_product.clear();
		for (int m = 0; m <= k-k_prev-1; m++){
			int p_append, q_append;
			p_append = All_Products.p_at_i(k_fix+m+1);
			q_append = All_Products.q_at_i(k_fix+m+1);
			Nth_product.insert(std::make_pair(m, new tpq(p_append, q_append)));
			k_Nthindex = m+1;
			Nth_product.at(m) -> print_info();
		};
		k_prev = k;
		k_fix = k;
		cout << "antiquark added" << endl << "--------------------------------" << endl;
	};
  	if (N_gluon > A) {
		for (int n = 0; n < std::max(k_Nthindex, 1); n+=1){
			All_Products = Tensor_Product(tpq(Nth_product.at(n) ->p,
			  Nth_product.at(n) ->q),tpq(1,1), All_Products, k);
			k = All_Products.Index;
		};
		Nth_product.clear();
		for (int m = 0; m <= k-k_prev-1; m++){
			int p_append, q_append;
			p_append = All_Products.p_at_i(k_fix+m+1);
			q_append = All_Products.q_at_i(k_fix+m+1);
			Nth_product.insert(std::make_pair(m, new tpq(p_append, q_append)));
			k_Nthindex = m+1;
			Nth_product.at(m) -> print_info();
		};
		k_prev = k;
		k_fix = k;
		cout << "gluon added" << endl << "--------------------------------" << endl;
	};	

  	A = A + 1;
  };
  //Breaks Here
  /*
  for(int n = 0; n < std::max(k_Nthindex, 1); n+=1){
	p = Nth_product.at(n) ->p;
	q = Nth_product.at(n) ->q;
	check_dup = Tpqmap_outer.find(p);
  	if (check_dup == Tpqmap_outer.end()){
		Tpqmap_outer.insert(std::make_pair(p, new Tpqmap_inner));
  	};
	Tpqmap_outer.at(p) ->Tpqmapinsert(p, q);
	Tpqmap_outer.at(p) ->mapi.at(q) ->print_info();
  };
  */	
  return 0;
}





/*-----------------------OLD FUNCTIONALITY, SAVE--------------------------------------------------





int special_add(int a, int b) {
	int sum;
	int b_digits = 0;
	float c;
	c = b;
	while (c >= 1){
		b_digits = b_digits+1;
		c = c/10;	
	};
	if (b == 0){
		b_digits = 1;
	};
	//sum = a*pow(10, b_digits)+b	
	sum = a+b*pow(10, -b_digits);
	return sum;
		
};


cout << Tpqmap_outer.at(A)->get_object(0) ->p, Tpqmap_outer.at(A)->get_object(0) ->q, Tpqmap_outer.at(A)->get_object(0) ->dimension << endl;


std::map<int, std::map<int, tpq*>> Tpqmap_outer;
std::map<int, tpq*> Tpqmap_inner;
Tpqmap_inner.insert(std::make_pair(0, new tpq(0,0)));
Tpqmap_outer.insert(std::make_pair(0, Tpqmap_inner));
	


class Tensor_Vec{
public:
  std::vector<int> Intermediary;
  Tensor_Vec(int si, int qi, int pi){
  	Intermediary = {si, qi, pi};
  };
  void print_info() {
	cout << Intermediary[0] << Intermediary[1] << Intermediary[2] << endl;
  };	
};

class Inner_Product_Map{
public:
  std::map<float, Tensor_Vec*> Map_Inner;
  void Tensorinsert(float k, int si, int qi, int pi) {
  	Map_Inner.insert(std::make_pair(k, new Tensor_Vec(si, qi, pi)));
  };
  int gets(float index) {
	return Map_Inner.at(index) -> Intermediary[0];
  };
  int getq(float index) {
	return Map_Inner.at(index) -> Intermediary[1];
  };
  int getp(float index) {
	return Map_Inner.at(index) -> Intermediary[2];
  };
};

void Tensor_Product(tpq tpq1, tpq tpq2){
  int p1, q1, p2, q2, s1, s2;
  int det = 2;
  s1 = 0, s2 = 0;
  p1 = tpq1.p, q1 = tpq1.q, p2 = tpq2.p, q2 = tpq2.q;
  int i = 1; //p2+q2+s2;
  float j = 0;
  if (p1 == 0 && q1 == 0) s1 = 1;
  if (p2 == 0 && q2 == 0) s2 = 1;
  std::map<int, Inner_Product_Map*> Product_Map;
  Product_Map.insert(std::make_pair(0, new Inner_Product_Map));
  Product_Map.at(0) -> Tensorinsert(4, s1, q1, p1);
  while (i <= s2+q2+p2){
  	j = 0;
  	Product_Map.insert(std::make_pair(i, new Inner_Product_Map));
//This won't work if needs to run more than about 45 times
  	while (j < i){
cout << "i - " << i << endl;
		if (i == 1){
			j+=1;
  			Product_Map.at(i) ->Tensorinsert(pow(2, 2), s1, q1, p1+1);
  			Product_Map.at(i) ->Tensorinsert(pow(3, 3), s1, q1+1, p1-1);
  			Product_Map.at(i) ->Tensorinsert(pow(5, 5), s1+1, q1-1, p1);
		} else { //This Loop isn't where it breaks
cout << "j - " << j << endl << "det - " << det << endl;
			s1 = Product_Map.at(i-1) -> gets(pow(det, j+det));
			q1 = Product_Map.at(i-1) -> getq(pow(det, j+det));
			p1 = Product_Map.at(i-1) -> getp(pow(det, j+det));
  			Product_Map.at(i) ->Tensorinsert(pow(2, j+det+1), s1, q1, p1+1);
  			Product_Map.at(i) ->Tensorinsert(pow(3, j+det+1), s1, q1+1, p1-1);
  			Product_Map.at(i) ->Tensorinsert(pow(5 ,j+det+1), s1+1, q1-1, p1);
			if (det == 2){ 
				det = 3;
			} else if (det == 3){ 
				det = 5;
			} else { 
				det = 2; 
				j++;
			};

		};
  	};
  	i+=1;
  };
  while (i <= 2*s2+2*q2+p2+1){
  	j = 0;
  	Product_Map.insert(std::make_pair(i, new Inner_Product_Map));
  	while (j < i){
		if (i == s2+q2+p2+1){
cout << j << endl;
			s1 = Product_Map.at(i-1) -> gets(pow(det, j+det));
			q1 = Product_Map.at(i-1) -> getq(pow(det, j+det));
			p1 = Product_Map.at(i-1) -> getp(pow(det, j+det));
  			Product_Map.at(i) ->Tensorinsert(pow(2, j+2), s1, q1+1, p1-1);
  			Product_Map.at(i) ->Tensorinsert(pow(3, j+3), s1+1, q1-1, p1);
			if (det == 2){ 
				det = 3;
			} else if (det == 3){ 
				det = 5;
			} else { 
				det = 2; 
				j++;
			};
		} else {
cout << i << endl;
			s1 = Product_Map.at(i-1) -> gets(pow(det, j+det));
			q1 = Product_Map.at(i-1) -> getq(pow(det, j+det));
			p1 = Product_Map.at(i-1) -> getp(pow(det, j+det));
  			Product_Map.at(i) ->Tensorinsert(pow(2, j+det+1), s1, q1+1, p1-1);
  			Product_Map.at(i) ->Tensorinsert(pow(3 ,j+det+1), s1+1, q1-1, p1);
			if (det == 2){
				det = 3;
			} else {
				det = 2; 
				j++;
			};
		};
  	};
  	i+=1;
  };
  if (s2 == 1){
	j = 0;
  	Product_Map.insert(std::make_pair(i, new Inner_Product_Map));
	float r = 0;
	while (j < 2*s2+2*q2+p2+1) {
		s1 = Product_Map.at(i-1) -> gets(pow(det, j+det));
		q1 = Product_Map.at(i-1) -> getq(pow(det, j+det));
		p1 = Product_Map.at(i-1) -> getp(pow(det, j+det));
  		//Product_Map.at(i) ->Tensorinsert(pow(2, j+det+1), s1, q1+1, p1-1);
  		Product_Map.at(i) ->Tensorinsert(r, s1+1, q1-1, p1);
		if (det == 2){
			det = 3;
		} else {
			det = 2; 
			j++;
		};
		r++;
	};
  } else {
	j = 0;
	Product_Map.insert(std::make_pair(i, new Inner_Product_Map));
	float r = 0;
	while (j < 2*s2+2*q2+p2+1) {
		s1 = Product_Map.at(i-1) -> gets(pow(det, j+det));
		q1 = Product_Map.at(i-1) -> getq(pow(det, j+det));
		p1 = Product_Map.at(i-1) -> getp(pow(det, j+det));
  		Product_Map.at(i) ->Tensorinsert(r, s1, q1, p1);
		Product_Map.at(i) ->Map_Inner.at(r) ->print_info();
		if (det == 2){
			det = 3;
		} else {
			det = 2; 
			j++;
		};
		r++;
	};
  };
  //cout << Product_Map.at(i) ->printall(r-1) << endl;
};

int main(){
  tpq a(2,0);
  tpq b(0,2);
  Tensor_Product(a, b);

  return 0;
}


int GetPmax(int Ain){
  return lrint(0.1+1.5*Ain);
};

*/