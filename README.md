# ML_Group_project_final
A repository for **Basics of Machine Learning** course group project. 
**Project name:** Unsupervised clustering of tumors

This group project was created for "Machine Learning: Theory and Application" course. The team members are as following : 
- **(Azizxodjayeva Azizaxon** (team leader)
- **Rakhimova Zarnigor** 
- **Aliyeva Diyorabonu**
- **Ibragimova Muslima**

### How to use the application?

The demo was shared using Gradio's temporary public link (`share=True`), which expires after 72 hours (or as soon as the host session/notebook stops running). Because the grading period has passed, the live link is no longer active—however, you can clone or copy the code and run it locally yourself.

#### Option 1: Run in Google Colab (No local setup required)
1. Upload the `.ipynb` file from this repository to [Google Colab](https://colab.research.google.com/).
2. Run all cells (`Runtime` → `Run all`)—any required packages (such as `gradio`) will install automatically if included in the setup cells, or you can run `!pip install gradio` in a top cell.
3. Click the local or `gradio.live` link printed at the bottom of the final cell.

#### Option 2: Run Locally
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/AziXiza/ML_Group_project_final.git](https://github.com/AziXiza/ML_Group_project_final.git)
   cd ML_Group_project_final
   ```
2. **Install dependencies and Jupyter:**
   ```bash
   pip install jupyter gradio numpy pandas scikit-learn matplotlib
   ```
3. **Launch the notebook:**
   ```bash
   jupyter notebook
   ```
Open the .ipynb file in the browser interface (or in VS Code) and run all cells from top to bottom. The Gradio interface will appear directly inside the notebook output

### The development process

The program is created and run within google colab ipynb notebook for the convenience of real-time collaborative editing.

The tasks were divided between team members as such:

1) **Library addition and feature selection** - Aliyeva Diyorabonu
2) **K value selection (Elbow method and Silhouette score) and final model training** - Azizxodjayeva Azizaxon
3) **Graphs, scatter plots and other data visualizations** - Ibragimova Muslima
4) **Gradio deployment and overall coding assistance for everyone** - Rakhimova Zarnigor

While the tasks were cleanly divided between team members, it is important to note that other team members may have edited parts for other team members as well, by their permission (code/variable name/structure changes, parameter tweaking, etc.).

Occasionally you may encounter comments left after # by different team members. They are mostly used for inter-team communication and clean code labeling.
``` bash
You can also click the **Preview** tab at the top of the GitHub editor right before committing to double-check that all lists and code boxes render properly.
```
