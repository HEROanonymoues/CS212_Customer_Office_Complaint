#include <iostream>
using namespace std;
#include <string>
#include <fstream>
#include <sstream>
#include <cctype>

struct Customer{

int id;
string name , phone;
Customer* next;

};

Customer* head = NULL;

const int n = 100;
int qArr[n];
int qCust[n];
string qIssue[n];
int front = -1,rear = -1,qCount = 0;

//resolved complaints stack

int stArr[n];
int stCust[n];
string stIssue[n];
int top = -1;

//complaint data , status whether it's pending or resolved or archived

struct Node{
int data;
int cust_id;
string issue;
string status;
Node* left;
Node* right;

Node (int id,int cid, string iss , string st){

data = id;
cust_id = cid;
issue = iss;
status = st;
left = right = NULL;}

};

const string stPending  = "Pending";
const string stResolved = "Resolved!";
const string stArchived = "Archived";

Node* root = NULL;

Node* searchBST(Node* r, int key);
bool customerHasComplaints(Node* r, int cid);
Node* deleteCustomerArchived(Node* r,int cid);

//removed spaces from start and end

string trim(string s){

int a = 0;
int b = (int)s.length() - 1;
while(a <= b && (s[a] == ' ' || s[a] == '\t' || s[a] == '\r'))
a++;
while(b >= a && (s[b] == ' ' || s[b] == '\t' || s[b] == '\r'))
b--;

if(a > b)
return "";
return s.substr(a, b - a + 1);}

//wrong input is not accepted max is 9 digits

bool readInt(string prompt , int& val){

string s;
while(true){

cout<<prompt;
if(!getline(cin, s))
return false;
s = trim(s);
if(s == ""){

cout<<"Invalid input,Please Enter a number"<<endl;
continue;
}

int i = 0;
bool neg = false;
if(s[0] == '-' || s[0] == '+'){
if(s[0] == '-')
neg = true;
i = 1;}

if(i == (int)s.length()){
cout<<"Invalid input, Please enter a number"<<endl;
continue;
}

bool ok = true;
for(int j = i ; j<(int)s.length(); j++){

if(s[j]<'0' || s[j] > '9'){
ok = false;
break;}
}

if(!ok){
cout<<"Invalid input , please enter a number"<<endl;
continue;}

while(i<(int)s.length() && s[i] == '0')
i++;
if((int)s.length() - i > 9){

cout<<"Number is too big, Enter a smaller number"<<endl;
continue;}

int num = 0;
for(; i < (int)s.length();i++){

num = num * 10 + (s[i] - '0');}

val = neg ? -num : num;
return true;}

}

//checkpoint

//read id , must be bigger than zero
bool readPositiveInt(string prompt , int& val){

while(true){
if(!readInt(prompt , val))
return false;
if(val > 0)
return true;
cout<<"id must be greater than zero!"<<endl;}

}

//read txt , txt can't be empty

bool readText(string prompt , string& out){

while(true){
cout<<prompt;
if(!getline(cin,out))
return false;
out = trim(out);
if(out != "")
return true;
cout<<"Input cannot be empty"<<endl;}

}

bool ValidateName(string name){

if(name.length() < 3 || name.length() > 30 || name.empty()){
return false;}

for(char c : name){

if(!isalpha(c) && c!= ' '){
return false;}
}

return true;
}

// name and check
bool readName(string prompt , string& out){
while(true){

if(!readText(prompt , out))
return false;
if(ValidateName(out))
return true;
cout<<"Invalid Name , 3 to 30 letters and spaces only!"<<endl;}

}

//phone number
bool readPhone(string prompt , string &out){

while(true){
if(!readText(prompt , out))
return false;
int i = 0;
if(out[0] == '+')
i = 1;
int digits = 0;
bool ok = true;

for(; i < (int)out.length(); i++){

if(out[i] < '0' || out[i] > '9'){
ok = false;
break;}

digits++;}

if(ok && digits >= 7 && digits <= 15)
return true;
cout<<"Invalid phone number, enter from 7 to 15 digits!"<<endl;}
}

//read issue , | is not allowed , breaks the save file
bool readIssue(string prompt , string& out){

while(true){
if(!readText(prompt, out))
return false;
if(out.find('|') == string::npos)
return true;
cout<<"Issue can't contain | , this can break save file!!"<<endl;}
}

//search for a customer by his id
bool searchCust(int key){

Customer* current = head;
while(current != NULL){
if(current -> id == key)
return true;
current  = current -> next;}

return false;}

//add a customer at the end , no duplicate (issue noted)
void insertCust(int id , string name , string phone){

if(searchCust(id)){
cout<<"Customer already exists"<<endl;
return;}

Customer* lk = new Customer();
lk->id = id;
lk->name = name;
lk->phone = phone;
lk->next = NULL;

if(head == NULL){
head = lk;
}else{
Customer* temp = head;
while(temp->next != NULL){
temp = temp-> next;}
temp->next = lk;}

cout<<"Customer added!"<<endl;
}

//checkpoint

//delete a customer , don't delete if he has complain (issue)

void deleteCust(int key){

if(!searchCust(key)){
cout<<"Not Found"<<endl;
return;}

if(customerHasComplaints(root , key)){

cout<<"Can't delete customer , customer has complaints!"<<endl;
return;}

Customer* temp = head;
Customer* prev = NULL;

if(temp != NULL && temp->id == key){
head = temp -> next;
delete temp;
root = deleteCustomerArchived(root,key);
cout<<"Customer deleted!"<<endl;
return;}

while(temp != NULL && temp->id != key){

prev = temp;
temp = temp->next;}

if(temp == NULL){

cout<<"Not found!"<<endl;
return;}

prev->next = temp->next;
delete temp;
root = deleteCustomerArchived(root,key);
cout<<"Customer deleted!"<<endl;}

//change customer name and phone
void updateCustomer(int key,string newName , string newPhone){

Customer* current = head;
while(current != NULL){

if(current->id == key){
current->name = newName;
current->phone = newPhone;
cout<<"Customer Updated!"<<endl;
return;}

current = current->next;}

cout<<"Not found!"<<endl;}

//print all customers
void printCustList(){
if(head == NULL){
cout<<"No customers"<<endl;
return;}

Customer* p = head;
while(p != NULL){

cout<<p->id<<"-"<<p->name<<" ["<<p->phone<<"]"<<endl;
p = p->next;}
}

//free customers list
void freeCustomers(){
Customer* temp = head;
while(temp != NULL){
Customer* nxt = temp->next;
delete temp;
temp = nxt;}

head = NULL;}

// true if queue empty
bool isEmptyQ(){
return(qCount == 0);}

//true if queue is full
bool isFullQ(){
return(qCount == n);
}

//get first complaint
int queueFront(){
if(isEmptyQ())
return -1;
return qArr[front];}

//how many complaints are waiting
int queueSize(){
return qCount;}

//add complaint to the queue
void enqueue(int id, int cid , string iss){
if(isFullQ()){
cout<<"Queue Overflow";
return;}

if(front == -1){

front = 0 , rear = 0;}
else{
rear = (rear + 1) % n;}

qArr[rear] = id;
qCust[rear] = cid;
qIssue[rear] = iss;
qCount++;}

//remove complaint from the queue by id
void removeFromQ(int id){
if(qCount == 0)
return;
int idx = -1;
for(int i = 0; i< qCount;i++){
int pos = (front + i) % n;
if(qArr[pos] == id){
idx = i;
break;}}

if(idx == -1)
return;
for(int i = idx;i < qCount - 1;i++){
int cur = (front + i) % n;
int nxt = (front + i + 1) % n;
qArr[cur] = qArr[nxt];
qCust[cur] = qCust[nxt];
qIssue[cur] = qIssue[nxt];}

qCount--;

if(qCount == 0){
front = -1;
rear = -1;
}else{
rear = (front + qCount - 1) % n;}

}

//checkpoint

//remove the first complaint from the queue
bool dequeue(int& id , int& cid , string& iss){
if(isEmptyQ())
return false;
id = qArr[front];
cid = qCust[front];
iss = qIssue[front];

qCount--;
if(qCount == 0){
front = -1 , rear = -1;
}else{
front = (front + 1) % n;}

return true;}

//show pending complaints
void displayQ(){
if(isEmptyQ()){
cout<<"Queue is empty"<<endl;
return;}

cout<<"Pending complaints: "<<queueSize()<<endl;
for(int i = 0;i< qCount;i++){
int pos = (front + i) % n;
cout<<"ID : "<<qArr[pos]<<" | Cust: "<<qCust[pos]<<" | "<<qIssue[pos]<<endl;}
}

//show pending complaints sorted by customer id
//bubble sort from the course , max 100 complaints so O(n^2) is fine
void sortPendingByCust(){
if(isEmptyQ()){
cout<<"Queue is empty"<<endl;
return;
}
int cnt = queueSize();
int ids[n];
int cids[n];
string issues[n];
for(int i = 0;i<cnt;i++){
int pos = (front + i) % n;
ids[i] = qArr[pos];
cids[i] = qCust[pos];
issues[i] = qIssue[pos];}

for(int i = 0;i<cnt - 1;i++){
for(int j = 0;j < cnt - 1;j++){
if(cids[j] > cids[j + 1]){

int t = cids[j];
cids[j] = cids[j + 1];
cids[j+1] = t;
t = ids[j];
ids[j] = ids[j + 1];
ids[j + 1] = t;
string t2 = issues[j];
issues[j] = issues[j + 1];
issues[j + 1] = t2;}
}}
for(int i = 0;i < cnt;i++){
cout<<"ID: "<<ids[i]<<" | Cust: "<<cids[i]<<" | "<<issues[i]<<endl;}
}

//true if stack empty
bool isEmptyS(){
return top == -1;
}

//true if stack is full
bool isFullS(){
return top == n-1;
}

//see last resolved complaint without removing it
int peek(){
if(isEmptyS())
return -1;
return stArr[top];}

//how many resolved complaints
int resolvedSize(){
return top + 1;}

//add a resolved complaint to the stack
void push(int id,int cid,string iss){
if(isFullS()){
cout<<"Stack Overflow"<<endl;
return;}

top++;
stArr[top] = id;
stCust[top] = cid;
stIssue[top] = iss;
}

//remove the last resolved complaint
//the complaint stay in the tree but becomes archived(this is an issue and important too!)

void pop(){
if(isEmptyS()){
cout<<"Stack Underflow!"<<endl;
return;}
int pid = peek();
top--;
Node* f = searchBST(root,pid);
if(f != NULL)
f->status = stArchived;
cout<<"Popped complaint ID: "<<pid<<" [Archived]"<<endl;}

//remove a complaint from stack by id
void removeFromS(int id){
int idx = -1;
for(int i = 0;i<=top;i++){
if(stArr[i] == id){
idx = i;
break;}
}

if(idx == -1)
return;
for(int i = idx;i<top;i++){
stArr[i] = stArr[i + 1];
stCust[i] = stCust[i + 1];
stIssue[i] = stIssue[i + 1];
}
top--;
}

//show resolved complaints
void displayS(){
if(isEmptyS()){
cout<<"Stack is empty"<<endl;
return;}

cout<<"Resolved complaints: "<<resolvedSize()<<endl;
for(int i = top;i >= 0;i--){

cout<<"ID: "<<stArr[i]<<" | Cust: "<<stCust[i]<<" | "<<stIssue[i]<<endl;}
}

Node* insertBST(Node* r,int id, int cid,string iss , string st){
if(r == NULL)
return new Node(id,cid,iss,st);
if(id < r->data)
r->left = insertBST(r->left,id,cid,iss,st);
else if(id > r->data)
r->right = insertBST(r->right,id,cid,iss,st);
return r;}

//search tree by id
Node* searchBST(Node* r,int key){
if(r == NULL)
return NULL;
if(r->data == key)
return r;
if(key > r->data)
return searchBST(r->right,key);
return searchBST(r->left , key);}

//change the issue txt of a complaint
//issue in 3 variables update all of them
void updateComplaintIssue(int id,string newIssue){
Node* f = searchBST(root,id);
if(f == NULL){
cout<<"Not found!"<<endl;
return;}

f->issue = newIssue;
for(int i = 0;i < qCount;i++){
int pos = (front + i) % n;
if(qArr[pos] == id)
qIssue[pos] = newIssue;}

for(int i = 0;i <= top;i++){
if(stArr[i] == id)
stIssue[i] = newIssue;}

cout<<"Complaint Updated!"<<endl;
}

//check if the customer still has complaints
bool customerHasComplaints(Node* r,int cid){
if(r == NULL)
return false;
if(r->cust_id == cid && (r->status == stPending || r->status == stResolved))
return true;
return customerHasComplaints(r->left,cid) || customerHasComplaints(r->right,cid);}

//print complaints sorted by id
void inorderTraversal(Node* r){
if(r == NULL)
return;
inorderTraversal(r->left);
cout<<r->data<<" | Cust: "<<r->cust_id<<" | "<<r->status<<" | "<<r->issue<<endl;
inorderTraversal(r->right);
}

//print complaints root first
//saving in preoder so loading rebuilds the same tree
void preorderTraversal(Node* r){
if(r == NULL)
return;
cout<<r->data<<" | Cust: "<<r->cust_id<<" | "<<r->status<<" | "<<r->issue<<endl;
preorderTraversal(r->left);
preorderTraversal(r->right);}

//save one complaint in preorder
void preorderSave(Node* r,ofstream& out){
if(r == NULL)
return;
out<<r->data<<"|"<<r->cust_id<<"|"<<r->status<<"|"<<r->issue<<endl;
preorderSave(r->left,out);
preorderSave(r->right,out);}

//find the smallest node in the right side
Node* getSuccessor(Node* curr){
curr = curr->right;
while(curr != NULL && curr->left != NULL)
curr = curr->left;
return curr;}

//delete from tree
Node* delNode(Node* r,int x){
if(r == NULL)
return r;
if(r->data > x)
r->left = delNode(r->left,x);
else if(r->data < x)
r->right = delNode(r->right , x);
else{
if(r -> left == NULL){
Node* temp = r->right;
delete r;
return temp;}

if(r->right == NULL){
Node* temp = r->left;
delete r;
return temp;}

Node* succ = getSuccessor(r);
r->data = succ->data;
r->cust_id = succ->cust_id;
r->issue = succ->issue;
r->status = succ->status;
r->right = delNode(r->right,succ->data);
}
return r;
}

//remove the archived complaints of a deleted customer
Node* deleteCustomerArchived(Node* r,int cid){
if(r == NULL)
return NULL;
r->left = deleteCustomerArchived(r->left,cid);
r->right = deleteCustomerArchived(r->right,cid);
if(r->cust_id == cid && r->status == stArchived)
return delNode(r,r->data);
return r;}

//free tree
void freeBST(Node* r){
if(r == NULL)
return;
freeBST(r->left);
freeBST(r->right);
delete r;}

//save and load files customers and complaints txt files
string fieldAt(string line, int idx){
size_t start = 0;
int cur = 0;
while(true){
size_t pos = line.find('|',start);
if(cur == idx){
if(pos == string::npos)
return line.substr(start);
return line.substr(start, pos - start);
}
if(pos == string::npos)
return "";
start = pos + 1;
cur++;}
}

//turn txt into a number
int textToInt(string s){
int num = 0;
for(int i = 0;i < (int)s.length();i++){
if(s[i] < '0' || s[i] > '9')
return 0;
num = num * 10 + (s[i] - '0');
}
return num;
}

//add a customer without printing
void loadInsertCust(int id,string name,string phone){
if(searchCust(id))
return;
Customer* lk = new Customer();
lk->id = id;
lk->name = name;
lk->phone = phone;
lk->next = NULL;
if(head == NULL){
head = lk;}
else{
Customer* temp = head;
while(temp->next != NULL)
temp = temp->next;
temp->next = lk;}
}

//save to file all that
void saveData(){
ofstream custFile("customers.txt");
Customer* p = head;
while(p != NULL){
custFile<<p->id<<"|"<<p->name<<"|"<<p->phone<<"|"<<endl;
p = p->next;}
custFile.close();

ofstream compFile("complaints.txt");
preorderSave(root,compFile);
compFile<<"QUEUE: ";
for(int i = 0;i < qCount;i++){
int pos = (front + i) % n;
compFile<<" "<<qArr[pos];}

compFile<<endl;
compFile<<"STACK:";
for(int i = 0;i <= top;i++){
compFile<<" "<<stArr[i];}

compFile<<endl;
compFile.close();
cout<<"Data saved to files!"<<endl;}

//load from the saved records
void loadData(){
ifstream custFile("customers.txt");
if(custFile.is_open()){
string line;
while(getline(custFile,line)){
if(line == "")
continue;
loadInsertCust(textToInt(fieldAt(line,0)), fieldAt(line,1) , fieldAt(line,2));}
custFile.close();}

ifstream compFile("complaints.txt");
if(!compFile.is_open())
return;
string line;
string queueLine = "";
string stackLine = "";
while(getline(compFile , line)){
if(line == "")
continue;
if(line.substr(0,6) == "QUEUE:"){
queueLine = line;
continue;}
if(line.substr(0,6) == "STACK:"){
stackLine = line;
continue;}

int id = textToInt(fieldAt(line,0));
int cid = textToInt(fieldAt(line,1));
string st = fieldAt(line,2);
//check old files status
if(st != stPending && st != stResolved && st != stArchived)
st = stPending;
string iss = fieldAt(line,3);
root = insertBST(root,id,cid,iss,st);}
compFile.close();

//rebuild stack and queue from saved ids
if(queueLine != ""){
stringstream ss(queueLine.substr(6));
int id;
while(ss >> id){
Node* f = searchBST(root,id);
if(f != NULL)
enqueue(f->data,f->cust_id,f->issue);}
}

if(stackLine != ""){
stringstream ss(stackLine.substr(6));
int id;
while(ss>>id){
Node* f = searchBST(root,id);
if(f != NULL)
push(f->data,f->cust_id,f->issue);}
}
}

//checkpoint

//================THE MAIN===================//
int main() {
int ch = 0,id,cid;
string name,phone,issue;
bool running = true;

loadData(); //load old data if exist

while(running){
cout<<"\n--- Customer Complaint Office ---\n";
cout<<"1.Add Customer"<<endl;
cout<<"2.Show Customers"<<endl;
cout<<"3.Delete Customer"<<endl;
cout<<"4.Add Complaint"<<endl;
cout<<"5.Show pending complaints"<<endl;
cout<<"6.Resolve next compalaint"<<endl;
cout<<"7.Show Resolved complaints"<<endl;
cout<<"8.Remove Last Resolved"<<endl;
cout<<"9.Search Complaint by ID"<<endl;
cout<<"10.Show All complaints(Sorted)"<<endl;
cout<<"11.Show All Complaints(preorder)"<<endl;
cout<<"12.Update Customer"<<endl;
cout<<"13.Update complaint"<<endl;
cout<<"14.Delete complaint"<<endl;
cout<<"15.Sort Pending by Customer ID"<<endl;
cout<<"16.Exit"<<endl;

if(!readInt("Enter choice:" , ch)){
break;}

switch(ch){
case 1 :
if(!readPositiveInt("ID ", cid)){running = false;break;}
if(searchCust(cid)){
cout<<"Customer already exists!"<<endl;
break;}

if(!readName("Name: ", name)){running = false;break;}
if(!readPhone("Phone",phone)){running = false;break;}
insertCust(cid,name,phone);
break;

case 2 :
printCustList();
break;
case 3 :
if(!readPositiveInt("ID to delete: ",cid)){running = false;break;}
deleteCust(cid);
break;
case 4 :
if(isFullQ()){
cout<<"Queue Overflow"<<endl;
break;}

if(!readPositiveInt("Complaint ID : ",id)){running = false;break;}
if(searchBST(root,id) != NULL){
cout<<"ID already used!"<<endl;
break;}

if(!readPositiveInt("Customer ID : ",cid)){running = false;break;}
if(!searchCust(cid)){
cout<<"Customer not found!"<<endl;
break;}

if(!readIssue("Issue: ",issue)){running = false;break;}
enqueue(id,cid,issue);
root = insertBST(root,id,cid,issue,stPending);
cout<<"Complaint saved!"<<endl;
break;

case 5 :
displayQ();
break;
case 6 :
if(isEmptyQ()){
cout<<"Queue Underflow!"<<endl;
}else if(isFullS()){
cout<<"Stack Overflow!"<<endl;
}else{
int rid,rcid;
string riss;
dequeue(rid,rcid,riss);
push(rid,rcid,riss);
Node* f = searchBST(root,rid);
if(f != NULL)
f->status = stResolved;
cout<<"Resolved complaint : "<<rid<<endl;}
break;

case 7 :
displayS();
break;
case 8 :
pop();
break;

case 9 :
if(!readPositiveInt("Enter ID : ",id)){running = false;break;}
{
Node* f = searchBST(root,id);
if(f == NULL)
cout<<"Not Found!"<<endl;
else
cout<<f->data<<" | Cust: "<<f->cust_id<<" | "<<f->status<<" | "<<f->issue<<endl;}

break;

case 10 :
if(root == NULL)
cout<<"No complaints"<<endl;
else
inorderTraversal(root);
break;

case 11 :
if(root == NULL)
cout<<"No complaints!"<<endl;
else
preorderTraversal(root);
break;

case 12 :
if(!readPositiveInt("ID: ",cid)){running = false;break;}
if(!searchCust(cid)){
cout<<"Not found!"<<endl;
break;}

if(!readName("New name : ", name)){running = false;break;}
if(!readPhone("New Phone: ",phone)){running = false;break;}
updateCustomer(cid,name,phone);
break;

case 13 :
if(!readPositiveInt("Complaint ID : ",id)){running  = false;break;}
if(searchBST(root,id) == NULL){
cout<<"NOT FOUND!"<<endl;
break;}

if(!readIssue("New issue: ",issue)){running = false;break;}
updateComplaintIssue(id,issue);
break;

case 14 :
if(!readPositiveInt("ID to delete : ",id)){running = false;break;}
if(searchBST(root,id) == NULL)
cout<<"Not found!"<<endl;
else{
removeFromQ(id);
removeFromS(id);
root = delNode(root,id);
cout<<"Deleted"<<endl;}
break;

case 15 :
sortPendingByCust();
break;

case 16 :
running = false;
break;
default :
cout<<"Invalid Choice!!"<<endl;}
}

saveData(); //save before exit (issue)
cout<<"Exiting..."<<endl;
freeCustomers();
freeBST(root);
root = NULL;

return 0;
}
