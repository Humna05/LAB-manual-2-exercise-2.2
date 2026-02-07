#include <iostream>
using namespace std;
struct song{
    int id;
    string title;
    string artist;
    int duration;
    song*p;
    song*n;
};
class Song{
    private:
    Song*start,*cur,*temp,*curSong;
    public:
    Song(){
        start=NULL;
        curSong=NULL;
    }
void insertSong(){
    if(start==NULL){
            start=new Song;
            start->id=1122;
            start->title="Riding";
            start->artist="S.U.T";
            start->duration=3;
            start->p=NULL;
            start->n=NULL;
           curSong=Song*;
 }
        else{
            cur=start;
            while(cur->n!=NULL){
                cur=cur->n;
           }
                temp=new Song;
                temp->id=3344;
                temp->title="Trunks";
                temp->artist="Asap Rocky";
                temp->duration=4;
                temp->p=cur;
                temp->n=NULL;
                cur->n=temp;
            }
        }
void search(string name){
        if(start==NULL){
        cout<<"list is empty so search can not be performed" << endl;}
        cur=start;
        while(cur!=NULL){
            if(cur->title==name){
                cout<<"Song found"<<endl;
                cout<<"ID :"<<cur ->id<<endl;
                cout<<"Title :"<<cur ->title<<endl;
                cout<<"Author :"<<cur ->artist<<endl;
                cout<<"DURATION  :"<<cur ->duration<<endl;
            }
            cur=cur->n;
        }
        cout<<"Song not found"<<endl;
    }
    
    void modify(string name){
        if (start == NULL){
            cout << "list is empty so modify can not be performed" << endl;
        }
        cur = start;
        while (cur != NULL){
            if(cur -> title == name){
                cur -> title="Kehlani";
                cur -> artist="Jordan Adetunji";
                 cout<<"Song is modified"<<endl;
                cout<<"ID :" <<cur-> id<<endl;
                cout<<"Title :"<<cur->title<<endl;
                cout<<"Artist :"<< cur -> artist << endl;
                cout<<"DUARTION  :"<< cur -> duration<< endl;
            }
            cur=cur->n;
        }
        cout << "Song not found" << endl;
    }
void display(){
         while (cur ->n != NULL){
             cout << "ID :"  << cur -> id << endl;
                cout << "Title :"  << cur -> title << endl;
                cout << "Artist :"  << cur -> artist << endl;
                cout << "DUARTION  :"  << cur -> duration<< endl;
                cur = cur -> n;
         }
         cout << "ID :"  << cur -> id << endl;
                cout << "Title :"  << cur -> title << endl;
                cout << "Artist :"  << cur -> artist << endl;
                cout << "DUARTION  :"  << cur -> duration<< endl;
    }
void playNext(){
    if(curSong == NULL){
        cout << "Playlist is empty" << endl;
    }
    if(curSong->!=NULL){
        curSong = curSong-> n;
        cout << "Now Playing:"<< curSong->title<< "by"<< curSong->artist<< endl;
    }
    else{
        cout << "Last song is playing" << endl;
    }
}
void playPrevious(){
    if(curSong == NULL){
        cout << "Playlist is empty" << endl;
    }
    if(curSong->p != NULL){
        curSong = curSong->p;
        cout << "Now Playing:"<< curSong->title<< "by"<< curSong->artist<< endl;
    }
    else{
        cout << "Last song is playing" << endl;
    }
}
};
int main() {
   int vol;
   song s1;
   s1.insert();
   s1.insert();
   s1.search("Riding");
   s1.modify("Riding");
   s1.display();
   s1.playNext();
   s1.playPrevious();
   return 0;
}
