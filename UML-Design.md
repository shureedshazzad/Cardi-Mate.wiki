# 

**Here is the UML design of _Cardi Mate_



![UML Class Diagram](https://github.com/shureedshazzad/Cardi-Mate/assets/121677087/04b6912f-78a6-419d-8ffb-3062acaa4e04)

# MainActivity5 Class:

## Variables:
* recyclerView: RecyclerView
* list: ArrayList<Cardmodel>
* databaseReference: DatabaseReference
* eventListener: ValueEventListener
* adapter: CardModelAdapter

## Methods:
* onCreate(in Bundle): void
* onDataChange(in DataSnapshot): void
* onCancelled(in DatabaseError): void

# CardModel:
## Variables:
All the attributes
## Methods:
Get And Set method of the attributes

# CardModelAdapter
## Variables:
* context: Context
* cardModelList: ArrayList<Cardmodel>
## Methods
* CardModelAdapter()
* onCreateViewHolder()
* onBindViewHolder()
* getItemCount(): int




