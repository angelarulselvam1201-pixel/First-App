import streamlit as st

st.set_page_config(page_title="Simple Calculator", page_icon="➗", layout="centered")

st.title("Simple Calculator")
st.write("A tiny calculator built with Streamlit — add, subtract, multiply, divide, power and modulo.")

# Inputs
col1, col2 = st.columns(2)
with col1:
    a = st.text_input("First number", value="0")
with col2:
    b = st.text_input("Second number", value="0")

op = st.selectbox("Operation", ["+", "-", "*", "/", "% (modulo)", "** (power)"])
precision = st.slider("Display precision (decimal places)", 0, 10, 4)

# Helper: parse numbers robustly
def parse_number(x):
    try:
        if "." in x:
            return float(x)
        return int(x)
    except Exception:
        try:
            return float(x)
        except:
            return None

num1 = parse_number(a.strip())
num2 = parse_number(b.strip())

def compute(n1, n2, operation):
    if n1 is None or n2 is None:
        return "Error: invalid number input"
    try:
        if operation == "+":
            return n1 + n2
        if operation == "-":
            return n1 - n2
        if operation == "*":
            return n1 * n2
        if operation == "/":
            return "Error: division by zero" if n2 == 0 else n1 / n2
        if operation == "% (modulo)":
            return "Error: modulo by zero" if n2 == 0 else n1 % n2
        if operation == "** (power)":
            return n1 ** n2
    except Exception as e:
        return f"Error: {e}"

if st.button("Calculate"):
    result = compute(num1, num2, op)
    if isinstance(result, (int, float)):
        if isinstance(result, float):
            st.success(f"Result: {round(result, precision)}")
        else:
            st.success(f"Result: {result}")
    else:
        st.error(result)

# Simple history stored in session state
if "history" not in st.session_state:
    st.session_state.history = []

if st.button("Add to history (if valid)"):
    res = compute(num1, num2, op)
    if isinstance(res, (int, float)):
        entry = f"{a} {op} {b} = {res}"
        st.session_state.history.append(entry)
        st.info("Added to history.")
    else:
        st.error("Cannot add invalid result to history.")

if st.session_state.history:
    st.subheader("History")
    for i, item in enumerate(reversed(st.session_state.history[-20:]), 1):
        st.write(f"{i}. {item}")

st.markdown("---")
st.caption("Tip: Enter integers or decimals (e.g. 3 or 2.5). For large computation, use caution with power operator.")
