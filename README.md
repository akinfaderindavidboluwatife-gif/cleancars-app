# cleancars-app
Mobile car wash booking app
import React, { useState } from "react";
import {
View,
Text,
StyleSheet,
FlatList,
TouchableOpacity,
TextInput,
Modal,
SafeAreaView
} from "react-native";

const SERVICES = [
{ id:"1", type:"Sedan", price:7000 },
{ id:"2", type:"SUV", price:9000 },
{ id:"3", type:"Truck", price:10000 },
{ id:"4", type:"Van", price:8500 },
{ id:"5", type:"Hatchback", price:6500 },
{ id:"6", type:"Coupe", price:6500 },
{ id:"7", type:"Convertible", price:7500 }
];

export default function App(){

const [bookings,setBookings] = useState([]);
const [modalVisible,setModalVisible] = useState(false);
const [selectedService,setSelectedService] = useState(null);
const [location,setLocation] = useState("");

const createBooking = () => {

if(!selectedService || location === ""){
return;
}

const newBooking = {
id: Date.now().toString(),
car:selectedService.type,
price:selectedService.price,
location:location,
status:"Scheduled"
};

setBookings([...bookings,newBooking]);

setLocation("");
setSelectedService(null);
setModalVisible(false);
};

const renderBooking = ({item}) => (
<View style={styles.card}>

<Text style={styles.car}>{item.car}</Text>

<Text>Price: ₦{item.price}</Text>

<Text>Location: {item.location}</Text>

<Text>Status: {item.status}</Text>

</View>
);

return(

<SafeAreaView style={styles.container}>

<Text style={styles.title}>CleanCars</Text>

<Text style={styles.subtitle}>
Professional Car Wash At Your Location
</Text>

<FlatList
data={bookings}
keyExtractor={(item)=>item.id}
renderItem={renderBooking}
/>

<TouchableOpacity
style={styles.bookButton}
onPress={()=>setModalVisible(true)}
>
<Text style={styles.bookText}>Book Car Wash</Text>
</TouchableOpacity>

<Modal
visible={modalVisible}
animationType="slide"
>

<View style={styles.modal}>

<Text style={styles.modalTitle}>
Select Car Type
</Text>

{SERVICES.map(service => (

<TouchableOpacity
key={service.id}
style={styles.service}
onPress={()=>setSelectedService(service)}
>

<Text style={styles.serviceText}>
{service.type} — ₦{service.price}
</Text>

</TouchableOpacity>

))}

<TextInput
placeholder="Enter your location"
value={location}
onChangeText={setLocation}
style={styles.input}
/>

<TouchableOpacity
style={styles.confirm}
onPress={createBooking}
>

<Text style={styles.confirmText}>
Confirm Booking
</Text>

</TouchableOpacity>

<TouchableOpacity
style={styles.cancel}
onPress={()=>setModalVisible(false)}
>

<Text>Cancel</Text>

</TouchableOpacity>

</View>

</Modal>

</SafeAreaView>

);
}

const styles = StyleSheet.create({

container:{
flex:1,
padding:20
},

title:{
fontSize:30,
fontWeight:"bold"
},

subtitle:{
marginBottom:20
},

card:{
backgroundColor:"#F2F2F2",
padding:15,
borderRadius:10,
marginBottom:10
},

car:{
fontSize:18,
fontWeight:"bold"
},

bookButton:{
backgroundColor:"#0EA5E9",
padding:15,
borderRadius:10,
alignItems:"center",
marginTop:20
},

bookText:{
color:"white",
fontWeight:"bold"
},

modal:{
flex:1,
padding:20,
paddingTop:60
},

modalTitle:{
fontSize:22,
marginBottom:20
},

service:{
backgroundColor:"#EEEEEE",
padding:15,
borderRadius:10,
marginBottom:10
},

serviceText:{
fontSize:16
},

input:{
borderWidth:1,
borderColor:"#ccc",
padding:10,
borderRadius:8,
marginTop:20
},

confirm:{
backgroundColor:"#16A34A",
padding:15,
borderRadius:10,
alignItems:"center",
marginTop:20
},

confirmText:{
color:"white",
fontWeight:"bold"
},

cancel:{
marginTop:20,
alignItems:"center"
}

});
