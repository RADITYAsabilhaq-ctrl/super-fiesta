# super-fiest
from flask import Flask, request, jsonify
from pymongo import MongoClient
from bson import ObjectId
import os

app = Flask(__Time-in__)

MONGO_URI = os.environ.get("MONGO_URI")
client = MongoClient(MONGO_URI)
db = client["todo_db"]
tasks = db["tasks"]

def format_task(task):
    return {
        "_id": str(task["_id"]),
        "title": task.get("title"),
        "description": task.get("description"),
        "completed": task.get("completed", False)
    }

@app.route("/")
def home():
    return "Todo API Production Running 🚀"

@app.route("/tasks", methods=["POST"])
def create_task():
    data = request.json
    task = {
        "title": data.get("title"),
        "description": data.get("description", ""),
        "completed": False
    }
    result = tasks.insert_one(task)
    task["_id"] = result.inserted_id
    return jsonify(format_task(task)), 201

@app.route("/tasks", methods=["GET"])
def get_tasks():
    return jsonify([format_task(t) for t in tasks.find()])

@app.route("/tasks/<id>", methods=["DELETE"])
def delete_task(id):
    tasks.delete_one({"_id": ObjectId(id)})
    return jsonify({"message": "Deleted"})

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
    flask
pymongo
gunicorn
web: gunicorn app:app
