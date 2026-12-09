# java-practice-program
basic java programming solutions

import java.util.ArrayList;
import java.util.Scanner;

public class TaskManager {

    static class Task {
        int id;
        String title;
        boolean completed;

        Task(int id, String title) {
            this.id = id;
            this.title = title;
            this.completed = false;
        }
    }

    static ArrayList<Task> tasks = new ArrayList<>();
    static Scanner sc = new Scanner(System.in);
    static int nextId = 1;

    public static void main(String[] args) {

        while (true) {
            System.out.println("\n===== TASK MANAGEMENT SYSTEM =====");
            System.out.println("1. Add Task");
            System.out.println("2. View Tasks");
            System.out.println("3. Complete Task");
            System.out.println("4. Delete Task");
            System.out.println("5. Exit");

            System.out.print("Enter your choice: ");
            int choice = sc.nextInt();
            sc.nextLine();

            switch (choice) {
                case 1:
                    addTask();
                    break;

                case 2:
                    viewTasks();
                    break;

                case 3:
                    completeTask();
                    break;

                case 4:
                    deleteTask();
                    break;

                case 5:
                    System.out.println("Thank you!");
                    return;

                default:
                    System.out.println("Invalid choice!");
            }
        }
    }

    static void addTask() {
        System.out.print("Enter task title: ");
        String title = sc.nextLine();

        tasks.add(new Task(nextId++, title));
        System.out.println("Task added successfully!");
    }

    static void viewTasks() {
        if (tasks.isEmpty()) {
            System.out.println("No tasks available.");
            return;
        }

        for (Task task : tasks) {
            System.out.println(
                task.id + ". " + task.title +
                " - " + (task.completed ? "Completed" : "Pending")
            );
        }
    }

    static void completeTask() {
        System.out.print("Enter task ID: ");
        int id = sc.nextInt();

        for (Task task : tasks) {
            if (task.id == id) {
                task.completed = true;
                System.out.println("Task completed!");
                return;
            }
        }

        System.out.println("Task not found.");
    }

    static void deleteTask() {
        System.out.print("Enter task ID: ");
        int id = sc.nextInt();

        boolean removed = tasks.removeIf(task -> task.id == id);

        if (removed) {
            System.out.println("Task deleted successfully!");
        } else {
            System.out.println("Task not found.");
        }
    }
}
