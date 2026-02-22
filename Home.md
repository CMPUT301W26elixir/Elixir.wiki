# CRC Cards

## Data Models

### **Class: User**
| Responsibility | Collaborators |
| :--- | :--- |
| - Store user profile data (uid, email, username, role) | |
| - Maintain account metadata (createdAt) | *None* |
| - Handle role-based permissions (Entrant, Organizer, Admin) | |

---

### **Class: UserEvent**
| Responsibility | Collaborators |
| :--- | :--- |
| - **Primary Event Model** (used for all main features) | |
| - Store event details (title, description, price, capacity) | |
| - Store timing (registration start/end, event dates) | *None* |
| - Store specialized data (geo requirement, QR data, poster URL) | |
| - Manage waiting list and link to Organizer ID | |

---

### **Class: EntrantLocation**
| Responsibility | Collaborators |
| :--- | :--- |
| - Store a single entrant's geolocation (latitude, longitude) | |
| - Link location data to a specific user UID | *None* |
| - Verify entry requirements based on device location | |

---

### **Class: NotificationList**
| Responsibility | Collaborators |
| :--- | :--- |
| - Store the state of all users for a specific lottery | |
| - Maintain distinct lists: invited, cancelled, waiting, final | *None* |
| - Facilitate the sampling/drawing of new applicants | |

---

### **Class: UNotifItem**
| Responsibility | Collaborators |
| :--- | :--- |
| - Model for a single user notification (e.g., lottery win, invite) | |
| - Store message content, sender, and event ID | *None* |
| - Track notification status and timestamp | |

---

### **Class: LotteryEngine**
| Responsibility | Collaborators |
| :--- | :--- |
| - Randomly select participants from the Waiting List | |
| - Trigger redraws if a participant declines an invitation | *NotificationList* |
| - Ensure fairness and respect event capacity limits | |