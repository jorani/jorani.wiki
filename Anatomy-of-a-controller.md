This page explains how to add your controller by respecting the way the application has been developed

# Constructor

The constructor (except session controller) checks if the user is connected to the application. If the user is not connected, it redirects to login page. Otherwise it loads some private properties such as :
* Data about the user that can be used in view (fullname, etc.)
* Privilege of the user for the access logic.
<br />
<tt>
    public function __construct() {<br />
        parent::__construct();<br />
        //Check if user is connected<br />
        if (!$this->session->userdata('logged_in')) {<br />
            $this->session->set_userdata('last_page', current_url());<br />
            redirect('session/login');<br />
        }<br />
        $this->load->model('users_model');<br />
        $this->fullname = $this->session->userdata('firstname') . ' ' .<br />
        $this->session->userdata('lastname');<br />
        $this->is_admin = $this->session->userdata('is_admin');<br />
        $this->user_id = $this->session->userdata('id');<br />
    }<br />
</tt>

# getUserContext

This function prepares data to be passed to the menu view such as the user fullname.

<br />
<tt>
    private function getUserContext() {<br />
        $data['fullname'] = $this->fullname;<br />
        $data['is_admin'] = $this->is_admin;<br />
        $data['user_id'] = $this->user_id;<br />
        return $data;<br />
    }<br />
</tt>

# Typical action

* A typical action starts by checking is the user can accessed to the function. This function level security check is performed by auth library. However, the check performed into auth library is very basic (based on the role of the user and the ownership of the manipulated object). Additional access logic should be added for more complex access rules.
* Remaining code relies on CI framework.

<br />
<tt>
   public function index() {<br />
        $this->auth->check_is_granted('list_users');<br />
        $data = $this->getUserContext();<br />
        $data['users'] = $this->users_model->get_users();<br />
        $data['title'] = 'Users';<br />
        $this->load->view('templates/header', $data);<br />
        $this->load->view('menu/index', $data);<br />
        $this->load->view('users/index', $data);<br />
        $this->load->view('templates/footer');<br />
    }<br />
</tt>