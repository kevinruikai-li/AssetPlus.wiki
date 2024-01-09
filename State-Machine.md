## State Machine Umple Diagram


<img width="870" alt="Screenshot 2023-11-09 at 9 14 15 PM" src="https://github.com/F2023-ECSE223/ecse223-group-project-p1/assets/113313900/d4e5de51-6ff6-48dd-a1b6-e6c894fa5de5">

## State Machine Code

```
class MaintenanceTicket {
  ticketStatus {
    Open {
      assign(HotelStaff ticketFixer, PriorityLevel priorityLevel, TimeEstimate timeEstimate, boolean isRequired) / {
        assignTo(ticketFixer);
        setPriorityLevel(priorityLevel);
        setTimeEstimate(timeEstimate);
        setRequiresManagerApproval(isRequired);
      }
      -> Assigned;
    }
    Assigned {
      startWork() -> InProgress;
    }
    InProgress {
      markAsResolved() [!requiresManagerApproval()] -> Closed;
      markAsResolved() [requiresManagerApproval()] -> Resolved;
    }
    Resolved {
      approveWork() -> Closed;
      disapproveWork(Date date, String reason) -> InProgress;
    }
    Closed {
    }
  }
  
  private void assignTo(HotelStaff hotelStaff) {
    setTicketFixer(hotelStaff);
  }
  private void setPriorityLevel(PriorityLevel priorityLevel) {
    setPriority(priorityLevel);
  }
  private void setTimeEstimate(TimeEstimate timeEstimate) {
    setTimeToResolve(timeEstimate);
  }
  private void setRequiresManagerApproval(boolean isRequired) {
    if (isRequired) {
      setFixApprover(getAssetPlus().getManager());
    }
  }
  private boolean requiresManagerApproval() {
    return hasFixApprover();
  }
}
```
## Transitions
Open to Assigned:
The trigger of this transition is 'assign', which then causes the actions assignTO (assigns the maintenance ticket to a specific HotelStaff), setPriorityLevel (sets the priority level of the ticket), setTimeEstimate (sets the time estimate for resolving the ticket), setRequiresManagerApproval (Sets whether manager approval is required).

Assigned to InProgress:
The trigger of this transition is 'startWork', the assigned hotel staff starts the maintenance and notifies the system.

InProgress to Resolved:
The trigger of this transition is 'markAsResolved' and the guard requiresManagerApproval() must evaluate to true.

From InProgress to Closed:
The trigger of this transition is 'markAsResolved' as well, however, the guard requiresManagerApproval() must evaluate to false.

From Resolved to InProgress:
The trigger of this transition is 'dissapproveWork', where the manager decides the maintenance done is not adequate, and sends it back to the InProgress state with an updated date and a new note explaining the further maintenance needed.

From Resolved to Closed:
The trigger of this transition is 'approveWork', where the manager decides the maintenance done is adequate and the ticket can now be closed.