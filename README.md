<!doctype html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Worker Database</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap');
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: 'IBM Plex Sans', system-ui, sans-serif;
    background: #f8fafc;
    color: #0f172a;
  }
  .mono { font-family: 'IBM Plex Mono', monospace; }
  .hidden { display: none !important; }

  /* Login screen */
  #loginScreen {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .login-box {
    background: white;
    border: 1px solid #e2e8f0;
    border-radius: 10px;
    padding: 32px;
    width: 100%;
    max-width: 360px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.06);
  }
  .login-box h1 { font-size: 18px; margin: 0 0 4px; }
  .login-box p { font-size: 13px; color: #64748b; margin: 0 0 20px; }
  input[type=password], input[type=text], input[type=date], input[type=tel], select {
    width: 100%;
    padding: 10px 12px;
    border: 1px solid #cbd5e1;
    border-radius: 6px;
    font-size: 14px;
    font-family: inherit;
  }
  input:focus, select:focus { outline: 2px solid #475569; outline-offset: 1px; }
  .btn {
    display: inline-flex; align-items: center; gap: 6px;
    padding: 10px 16px; border-radius: 6px; font-size: 14px; font-weight: 500;
    border: 1px solid #cbd5e1; background: white; cursor: pointer;
  }
  .btn:hover { background: #f1f5f9; }
  .btn-primary { background: #0f172a; color: white; border-color: #0f172a; }
  .btn-primary:hover { background: #1e293b; }
  .btn-danger { color: #b91c1c; border-color: #fecaca; background: #fef2f2; }
  .btn-danger:hover { background: #fee2e2; }
  .btn-block { width: 100%; justify-content: center; }
  .error-msg { color: #b91c1c; font-size: 13px; margin-top: 10px; min-height: 16px; }

  /* App layout */
  #app { max-width: 1200px; margin: 0 auto; padding: 24px 16px; }
  header.topbar { display: flex; justify-content: space-between; align-items: flex-start; gap: 12px; flex-wrap: wrap; margin-bottom: 20px; }
  header.topbar h1 { font-size: 20px; margin: 0; }
  header.topbar .sub { font-size: 13px; color: #64748b; margin-top: 2px; }
  .actions { display: flex; gap: 8px; flex-wrap: wrap; }

  .stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-bottom: 16px; }
  .stat-card { background: white; border: 1px solid #e2e8f0; border-radius: 8px; padding: 12px; cursor: pointer; text-align: left; }
  .stat-card.active { border-color: #475569; }
  .stat-card .label { font-size: 11px; text-transform: uppercase; letter-spacing: 0.04em; color: #64748b; display: flex; gap: 6px; align-items: center; }
  .stat-card .value { font-size: 24px; font-weight: 600; margin-top: 4px; }
  .stat-card.urgent.active { border-color: #d97706; background: #fffbeb; }
  .stat-card.expired.active { border-color: #dc2626; background: #fef2f2; }

  .toolbar { display: flex; gap: 8px; margin-bottom: 16px; flex-wrap: wrap; }
  .toolbar input[type=text] { flex: 1; min-width: 200px; }
  select.company-filter { width: auto; }

  table { width: 100%; border-collapse: collapse; font-size: 13.5px; background: white; }
  thead tr { background: #f8fafc; border-bottom: 1px solid #e2e8f0; }
  th { text-align: left; padding: 10px 12px; font-size: 11px; text-transform: uppercase; letter-spacing: 0.03em; color: #64748b; }
  td { padding: 10px 12px; border-bottom: 1px solid #f1f5f9; vertical-align: middle; }
  tbody tr:hover { background: #f8fafc; }
  .table-wrap { border: 1px solid #e2e8f0; border-radius: 8px; overflow: hidden; overflow-x: auto; background: white; }

  .avatar { width: 32px; height: 32px; border-radius: 6px; object-fit: cover; background: #e2e8f0; }
  .avatar-placeholder { width: 32px; height: 32px; border-radius: 6px; background: #e2e8f0; display: flex; align-items: center; justify-content: center; font-size: 11px; color: #94a3b8; }

  .badge { display: inline-flex; align-items: center; gap: 4px; padding: 2px 8px; border-radius: 5px; border: 1px solid; font-size: 12px; font-family: 'IBM Plex Mono', monospace; white-space: nowrap; }
  .badge.ok { background: #ecfdf5; color: #047857; border-color: #a7f3d0; }
  .badge.soon { background: #fefce8; color: #a16207; border-color: #fde68a; }
  .badge.urgent { background: #fffbeb; color: #b45309; border-color: #fcd34d; }
  .badge.expired { background: #fef2f2; color: #b91c1c; border-color: #fecaca; }
  .badge.none { background: #f8fafc; color: #94a3b8; border-color: #e2e8f0; }

  .company-tag { font-size: 11.5px; padding: 2px 7px; border-radius: 10px; background: #f1f5f9; color: #475569; white-space: nowrap; }
  .icon-btn { padding: 6px; border-radius: 5px; border: none; background: transparent; cursor: pointer; color: #64748b; }
  .icon-btn:hover { background: #f1f5f9; color: #0f172a; }
  .icon-btn.danger:hover { background: #fef2f2; color: #b91c1c; }

  .empty-state { text-align: center; padding: 60px 20px; color: #64748b; }

  /* Modal */
  .modal-overlay { position: fixed; inset: 0; background: rgba(15,23,42,0.45); display: flex; align-items: center; justify-content: center; padding: 16px; z-index: 50; }
  .modal { background: white; border-radius: 10px; width: 100%; max-width: 600px; max-height: 90vh; overflow-y: auto; box-shadow: 0 10px 30px rgba(0,0,0,0.15); }
  .modal-header { display: flex; justify-content: space-between; align-items: center; padding: 16px 20px; border-bottom: 1px solid #e2e8f0; }
  .modal-header h2 { font-size: 16px; margin: 0; }
  .modal-body { padding: 20px; }
  .modal-footer { display: flex; justify-content: flex-end; gap: 8px; padding: 14px 20px; border-top: 1px solid #e2e8f0; }
  .close-btn { border: none; background: none; cursor: pointer; color: #94a3b8; font-size: 18px; }
  .close-btn:hover { color: #0f172a; }

  .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .form-grid .full { grid-column: 1 / -1; }
  .field label { display: block; font-size: 12px; font-weight: 500; color: #475569; margin-bottom: 4px; }
  .field .required { color: #dc2626; }

  .photo-upload { display: flex; align-items: center; gap: 12px; }
  .photo-preview { width: 64px; height: 64px; border-radius: 8px; object-fit: cover; background: #f1f5f9; border: 1px solid #e2e8f0; }
  .photo-placeholder { width: 64px; height: 64px; border-radius: 8px; background: #f1f5f9; border: 1px solid #e2e8f0; display: flex; align-items: center; justify-content: center; color: #94a3b8; font-size: 11px; text-align: center; }

  footer.note { font-size: 12px; color: #94a3b8; margin-top: 16px; }
  .toast { position: fixed; bottom: 20px; right: 20px; background: #0f172a; color: white; padding: 10px 16px; border-radius: 8px; font-size: 13px; z-index: 100; }
</style>
</head>
<body>

<div id="loginScreen" class="hidden">
  <div class="login-box">
    <h1>Worker Database</h1>
    <p>Enter your password to continue.</p>
    <form id="loginForm">
      <input type="password" id="loginPassword" placeholder="Password" autofocus />
      <button type="submit" class="btn btn-primary btn-block" style="margin-top:10px;">Log In</button>
      <div class="error-msg" id="loginError"></div>
    </form>
  </div>
</div>

<div id="setupNotice" class="hidden">
  <div id="loginScreen" style="display:flex;">
    <div class="login-box">
      <h1>No password set yet</h1>
      <p>Open a terminal in this folder and run:</p>
      <p class="mono" style="background:#f1f5f9;padding:8px;border-radius:6px;">node setup.js</p>
      <p>Then reload this page.</p>
    </div>
  </div>
</div>

<div id="app" class="hidden">
  <header class="topbar">
    <div>
      <h1>Worker Records</h1>
      <div class="sub">4 companies, one shared database. Sponsor and working company can differ.</div>
    </div>
    <div class="actions">
      <button class="btn" id="manageCompaniesBtn">Companies</button>
      <button class="btn" id="exportBtn">Export CSV</button>
      <button class="btn btn-primary" id="addWorkerBtn">+ Add Worker</button>
      <button class="btn" id="logoutBtn">Log Out</button>
    </div>
  </header>

  <div class="stats">
    <button class="stat-card" id="statTotal" data-filter="all">
      <div class="label">Total Workers</div>
      <div class="value mono" id="statTotalVal">0</div>
    </button>
    <button class="stat-card urgent" id="statUrgent" data-filter="urgent">
      <div class="label">Expiring ≤30 days</div>
      <div class="value mono" id="statUrgentVal">0</div>
    </button>
    <button class="stat-card expired" id="statExpired" data-filter="expired">
      <div class="label">Expired</div>
      <div class="value mono" id="statExpiredVal">0</div>
    </button>
  </div>

  <div class="toolbar">
    <input type="text" id="searchInput" placeholder="Search name, ID, passport, phone, nationality..." />
    <select id="companyFilter" class="company-filter">
      <option value="all">All companies</option>
    </select>
  </div>

  <div class="table-wrap">
    <table id="workerTable">
      <thead>
        <tr>
          <th></th>
          <th>Name</th>
          <th>Sponsor Co.</th>
          <th>Working Co.</th>
          <th>Nationality</th>
          <th>ID Number</th>
          <th>Passport</th>
          <th>Visa Expiry</th>
          <th>Labor Card</th>
          <th></th>
        </tr>
      </thead>
      <tbody id="workerTbody"></tbody>
    </table>
    <div class="empty-state hidden" id="emptyState">No workers yet. Add one to get started.</div>
  </div>

  <footer class="note">Data is stored locally in this app's database file on your laptop. Back up the <code>data</code> folder periodically.</footer>
</div>

<!-- Worker Form Modal -->
<div class="modal-overlay hidden" id="workerModalOverlay">
  <div class="modal">
    <div class="modal-header">
      <h2 id="workerModalTitle">Add Worker</h2>
      <button class="close-btn" id="closeWorkerModal">&times;</button>
    </div>
    <div class="modal-body">
      <form id="workerForm">
        <div class="field full" style="margin-bottom:14px;">
          <label>Photo</label>
          <div class="photo-upload">
            <img id="photoPreview" class="photo-preview hidden" />
            <div id="photoPlaceholder" class="photo-placeholder">No photo</div>
            <input type="file" id="photoInput" accept="image/jpeg,image/png,image/webp" />
          </div>
        </div>
        <div class="form-grid">
          <div class="field full">
            <label>Full Name <span class="required">*</span></label>
            <input type="text" id="f_name" required />
          </div>
          <div class="field">
            <label>Phone Number</label>
            <input type="text" id="f_phone" />
          </div>
          <div class="field">
            <label>Nationality</label>
            <input type="text" id="f_nationality" />
          </div>
          <div class="field">
            <label>National ID Number</label>
            <input type="text" id="f_idNumber" />
          </div>
          <div class="field">
            <label>Passport Number</label>
            <input type="text" id="f_passportNumber" />
          </div>
          <div class="field">
            <label>Date of Birth</label>
            <input type="date" id="f_dob" />
          </div>
          <div class="field">
            <label>Job Title</label>
            <input type="text" id="f_jobTitle" />
          </div>
          <div class="field">
            <label>Date of Joining</label>
            <input type="date" id="f_dateOfJoining" />
          </div>
          <div class="field">
            <label>Visa Expiry</label>
            <input type="date" id="f_visaExpiry" />
          </div>
          <div class="field">
            <label>Labor Card Expiry</label>
            <input type="date" id="f_laborCardExpiry" />
          </div>
          <div class="field">
            <label>Emirate ID Expiry</label>
            <input type="date" id="f_emirateIdExpiry" />
          </div>
          <div class="field"></div>
          <div class="field">
            <label>Sponsor Company (on whose visa)</label>
            <select id="f_sponsorCompanyId"></select>
          </div>
          <div class="field">
            <label>Working Company (who they work for)</label>
            <select id="f_workingCompanyId"></select>
          </div>
          <div class="field full">
            <label>Notes</label>
            <input type="text" id="f_notes" placeholder="Optional" />
          </div>
        </div>
      </form>
    </div>
    <div class="modal-footer">
      <button class="btn" id="cancelWorkerBtn">Cancel</button>
      <button class="btn btn-primary" id="saveWorkerBtn">Save</button>
    </div>
  </div>
</div>

<!-- Companies Modal -->
<div class="modal-overlay hidden" id="companiesModalOverlay">
  <div class="modal" style="max-width:420px;">
    <div class="modal-header">
      <h2>Companies</h2>
      <button class="close-btn" id="closeCompaniesModal">&times;</button>
    </div>
    <div class="modal-body">
      <div id="companiesList" style="margin-bottom:14px;"></div>
      <div style="display:flex;gap:8px;">
        <input type="text" id="newCompanyName" placeholder="New company name" style="flex:1;" />
        <button class="btn" id="addCompanyBtn">Add</button>
      </div>
      <div class="error-msg" id="companyError"></div>
    </div>
  </div>
</div>

<!-- Delete confirm -->
<div class="modal-overlay hidden" id="deleteModalOverlay">
  <div class="modal" style="max-width:360px;">
    <div class="modal-header">
      <h2>Delete this record?</h2>
      <button class="close-btn" id="closeDeleteModal">&times;</button>
    </div>
    <div class="modal-body">
      <p style="font-size:13px;color:#64748b;">This permanently deletes the worker record and their photo. This cannot be undone.</p>
    </div>
    <div class="modal-footer">
      <button class="btn" id="cancelDeleteBtn">Cancel</button>
      <button class="btn btn-danger" id="confirmDeleteBtn">Delete</button>
    </div>
  </div>
</div>

<div id="toast" class="toast hidden"></div>

<script src="app.js"></script>
</body>
</html>