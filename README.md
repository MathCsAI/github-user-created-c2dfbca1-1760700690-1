# GitHub User Profile Fetcher

This is a single-page web application built with vanilla HTML, CSS, and JavaScript, leveraging Bootstrap for a responsive and professional user interface. It allows users to fetch a GitHub profile by username and display the account's creation date. An optional GitHub Personal Access Token (PAT) can be provided to handle higher API rate limits or access data that requires authentication.

## Features

*   **GitHub User Fetch:** Input a GitHub username to retrieve public profile information.
*   **Account Creation Date:** Displays the user's account creation date in `YYYY-MM-DD UTC` format.
*   **Optional Personal Access Token (PAT):** Users can provide a GitHub PAT to authenticate requests, which can help bypass rate limits for unauthenticated requests or access private repositories/organizations (if the token has the necessary scopes). The token is sent securely via the `Authorization: Bearer` header.
*   **Loading States:** Provides visual feedback during API calls with a loading spinner and messages.
*   **Error Handling:** Displays user-friendly error messages for network issues, invalid usernames, or API errors.
*   **Responsive Design:** Built with Bootstrap 5 to ensure a great experience on various screen sizes.
*   **Vanilla Stack:** Pure HTML, CSS, and JavaScript with no build tools or complex frameworks.

## Technologies Used

*   **HTML5:** Structure of the web page.
*   **CSS3:** Styling and layout, including custom styles.
*   **JavaScript (ES6+):** Client-side logic for fetching data and updating the DOM.
*   **Bootstrap 5 (via CDN):** For responsive design, UI components (forms, buttons, alerts, cards), and overall styling.

## Setup and Usage

1.  **Clone the repository:** (If this were a repo, you'd clone it. For this output, simply save the `index.html`, `README.md`, and `LICENSE` files).
2.  **Open `index.html`:** Simply open the `index.html` file in your web browser. No server is required, as it's a completely client-side application.

### How to Use

1.  **Enter GitHub Username:** In the "GitHub Username" field, type the username of the GitHub profile you want to fetch (e.g., `octocat`, `github`).
2.  **Optional Token:** If you have a GitHub Personal Access Token (PAT), you can paste it into the "Optional GitHub Personal Access Token (PAT)" field. This is not required for public user data but can be beneficial for authenticated requests.
3.  **Click "Fetch GitHub User":** Click the button to initiate the API call.
4.  **View Results:**
    *   A loading message will appear while the data is being fetched.