import React, { useState } from "react";

function App() {
  // Input States
  const [name, setName] = useState("");
  const [city, setCity] = useState("");
  const [age, setAge] = useState("");
  const [pincode, setPincode] = useState("");
  const [status, setStatus] = useState("Yes");

  // Store Users
  const [users, setUsers] = useState([]);

  // Edit State
  const [editIndex, setEditIndex] = useState(null);

  // Submit Form
  const handleSubmit = (e) => {
    e.preventDefault();

    if (!name || !city || !age || !pincode) {
      alert("All fields are mandatory");
      return;
    }

    const userData = {
      name,
      city,
      age,
      pincode,
      status,
    };

    // UPDATE
    if (editIndex !== null) {
      const updatedUsers = [...users];
      updatedUsers[editIndex] = userData;
      setUsers(updatedUsers);
      setEditIndex(null);
    }
    // CREATE
    else {
      setUsers([...users, userData]);
    }

    // Clear Fields
    setName("");
    setCity("");
    setAge("");
    setPincode("");
    setStatus("Yes");
  };

  // DELETE
  const handleDelete = (index) => {
    const filteredUsers = users.filter((_, i) => i !== index);
    setUsers(filteredUsers);
  };

  // EDIT
  const handleEdit = (index) => {
    const selectedUser = users[index];

    setName(selectedUser.name);
    setCity(selectedUser.city);
    setAge(selectedUser.age);
    setPincode(selectedUser.pincode);
    setStatus(selectedUser.status);

    setEditIndex(index);
  };

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      {/* FORM */}
      <div className="bg-white shadow-md rounded-lg p-6">
        <h2 className="text-2xl font-bold text-center mb-6">Simple CRUD App</h2>

        <form onSubmit={handleSubmit}>
          <div className="grid grid-cols-1 md:grid-cols-6 gap-3">
            {/* Name */}
            <input
              type="text"
              placeholder="Enter Name"
              value={name}
              maxLength={20}
              onChange={(e) => setName(e.target.value)}
              className="border border-gray-300 rounded-md px-3 py-2"
            />

            {/* City */}
            {/* <input
              type="text"
              placeholder="Enter City"
              value={city}
              maxLength={20}
              onChange={(e) => setCity(e.target.value)}
              className="border border-gray-300 rounded-md px-3 py-2"
            /> */}
            <select
              value={city}
              onChange={(e) => setCity(e.target.value)}
              className="border border-gray-300 rounded-md px-3 py-2"
            >
              <option value="">Select City</option>
              <option value="Delhi">Delhi</option>
              <option value="Noida">Noida</option>
              <option value="Banglore">Banglore</option>
              <option value="Rohtak">Rohtak</option>
            </select>

            {/* Age */}
            <input
              type="number"
              placeholder="Enter Age"
              value={age}
              onChange={(e) => setAge(e.target.value)}
              className="border border-gray-300 rounded-md px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-400"
            />

            {/* Pincode */}
            <input
              type="text"
              placeholder="Enter Pincode"
              value={pincode}
              maxLength={6}
              // onChange={(e) => setPincode(e.target.value)}
              onChange={(e) => {
                const value = e.target.value.replace(/\D/g, "");
                setPincode(value);
              }}
              className="border border-gray-300 rounded-md px-3 py-2 focus:outline-none focus:ring-2 focus:ring-blue-400"
            />

            {/* Toggle */}
            <div className="flex items-center gap-2">
              <input
                type="checkbox"
                checked={status === "Yes"}
                onChange={(e) => setStatus(e.target.checked ? "Yes" : "No")}
                className="w-5 h-5"
              />

              <label className="font-medium">
                {status === "Yes" ? "Yes" : "No"}
              </label>
            </div>

            {/* Button */}
            <button
              type="submit"
              className={`px-4 py-2 rounded-md text-white font-medium ${
                editIndex !== null
                  ? "bg-yellow-500 hover:bg-yellow-600"
                  : "bg-blue-500 hover:bg-blue-600"
              }`}
            >
              {editIndex !== null ? "Update" : "Add"}
            </button>
          </div>
        </form>
      </div>

      {/* TABLE */}
      <div className="bg-white shadow-md rounded-lg p-6 mt-6 overflow-x-auto">
        <h3 className="text-xl font-bold text-center mb-4">User Data</h3>

        <table className="w-full border border-gray-300 text-center">
          <thead className="bg-gray-100">
            <tr>
              <th className="border p-2">Name</th>
              <th className="border p-2">City</th>
              <th className="border p-2">Age</th>
              <th className="border p-2">Pincode</th>
              <th className="border p-2">Status</th>
              <th className="border p-2">Actions</th>
            </tr>
          </thead>

          <tbody>
            {users.map((user, index) => (
              <tr key={index}>
                <td className="border p-2">{user.name}</td>
                <td className="border p-2">{user.city}</td>
                <td className="border p-2">{user.age}</td>
                <td className="border p-2">{user.pincode}</td>
                <td className="border p-2">{user.status}</td>

                <td className="border p-2 space-x-2">
                  <button
                    onClick={() => handleEdit(index)}
                    className="bg-yellow-500 hover:bg-yellow-600 text-white px-3 py-1 rounded-md"
                  >
                    Edit
                  </button>

                  <button
                    onClick={() => handleDelete(index)}
                    className="bg-red-500 hover:bg-red-600 text-white px-3 py-1 rounded-md"
                  >
                    Delete
                  </button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );
}

export default App;


