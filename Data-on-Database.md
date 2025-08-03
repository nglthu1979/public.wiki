# Song

| songID  | songName                    | url         |
| :-------| :-------------------------: | ----------: |
| bh01    | Beverly Hills               | q0EpIzx9pi0 |
| song341 | Summer                      | ic8j13piAhQ |
| song406 | Just the way you are        | u7XjPmN-tHw |
| song463 | Some one Like You           | hLQl3WQQoQ0 |
| song500 | Do I wanna know             | bpOSxM0rNPM |
| song644 | Always Remember Us this way | 5vheNbQlsyU |
| song995 | I wanna be yours            | nyuo9-OjNNg |
| song999 | Hello Vietnam               | NCPCoAtCqfc |
| song111 | Day Tripper                 | 2IbPn5j2YKk |
| song112 | Die With Smile              | zgaCZOQCpp8|
| song9999 | Woman In Love               | hQLGCX8D-1Y|

insert into song values('song111','Day Tripper', '2IbPn5j2YKk');


# Note


| noteID | songID  | noteLink         |
| :------| :-----: | ---------------: |
| n01    | song500 | doIwannaknow.JPG |
| n02    | bh01    | BeverlyHills.png | 
| n03    | song111 | DayTripper.JPG   |
| n04    | song112 | DieWithASmile.JPG |
| n05    | song341 | uploading2.png   |
| n06    |song406  | uploading2.png |
| n07    |song463 | uploading2.png |
| n08   |song644 |  uploading2.png |
| n09  | song995 |  uploading2.png |
| n10 | song999 |  uploading2.png |
| n11 | song9999 |  uploading2.png |


insert into note values('n02','bh01','BeverlyHills.png'), ('n03', 'song111', 'DayTripper.JPG'), ('n04','song112', 'DieWithASmile.JPG'), ('n05','song341','uploading2.png'), ('n06', 'song406', 'uploading2.png'), ('n07','song463', 'uploading2.png'), ('n08','song644', 'uploading2.png'),('n09','song995', 'uploading2.png'), ('n10','song999', 'uploading2.png');

alter table note add column mainNote varchar(200);

//woman in love
update note set mainNote='| Eb  Ab | Eb  Ab | B  Db | Gb | Db | B | Ab | Bb |' where songID='song9999';

//day tripper
update note set mainNote='| E7(Got) %  %(take)  % | A7(Got) %  E(take) % | F#(day)  %(tripper)  %(one)  %(yeah) | A(so) Ab(long) C#(out)  B(out) |' where songID='song111';

//Beverly Hills  bh01

update note set mainNote='| F5  Bb5 | F5  Bb5 | F5 Bb5  |C5  E5 |' where songID='bh01';


# Drum

| drumID | drumLink    | songID | noteID |
| :------| :---------: | -----: |------: |
| d01    | Xxegkmgnx9Y | sxx    | nxx    |

# lyric

| lyricID | songID    | lyricName 
| :------| :---------: | -----: |
| l01   | song500 | doIwannaKnow_lyrics.png | 
| l02   | song9999 | womanInLoveFull.png  | 


create table lyric(lyricID varchar(20) primary key, songID varchar(20), lyricName varchar(100));
insert into lyric values('l01', 'song500','doIwannaKnow_lyrics.png'), ('l02', 'song9999', 'womanInLoveFull.png')
//uploading

insert into lyric values ('l03','bh01','uploading2.png'),('l04','song111','uploading2.png'),('l05','song112','uploading2.png'),('l06','song431','uploading2.png'),('l07','song406','uploading2.png'),('l08','song463','uploading2.png'),('l09','song644','uploading2.png'),('l10','song995','uploading2.png'),('l11','song999','uploading2.png');
 



