// src/App.js
import React, { useState } from 'react';

function App() {
  const [tickets, setTickets] = useState([]);
  const [formData, setFormData] = useState({
    subject: '',
    description: '',
  });

  const handleChange = (e) => {
    setFormData({ ...formData, [e.target.name]: e.target.value });
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const newTicket = {
      ...formData,
      id: Date.now(),
      status: 'Open',
    };
    setTickets([...tickets, newTicket]);
    setFormData({ subject: '', description: '' });
  };

  return (
    <div style={{ padding: 20, fontFamily: 'Arial' }}>
      <h1>QuickDesk - Help Desk</h1>

      <form onSubmit={handleSubmit} style={{ marginBottom: 20 }}>
        <input
          name="subject"
          placeholder="Subject"
          value={formData.subject}
          onChange={handleChange}
          style={{ width: '100%', padding: 8, marginBottom: 10 }}
          required
        />
        <textarea
          name="description"
          placeholder="Description"
          value={formData.description}
          onChange={handleChange}
          style={{ width: '100%', padding: 8, marginBottom: 10 }}
          required
        />
        <button type="submit" style={{ padding: 10 }}>Create Ticket</button>
      </form>

      <h2>Tickets</h2>
      {tickets.map(ticket => (
        <div key={ticket.id} style={{ border: '1px solid #ccc', padding: 10, marginBottom: 10 }}>
          <h3>{ticket.subject}</h3>
          <p>{ticket.description}</p>
          <p><strong>Status:</strong> {ticket.status}</p>
        </div>
      ))}
    </div>
  );
}

export default App;
