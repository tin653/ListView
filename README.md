import 'package:flutter/material.dart';

// 1. Data Model
class Expense {
  final String title;
  final double amount;
  final String date;

  Expense({required this.title, required this.amount, required this.date});
}

void main() => runApp(const MaterialApp(home: ExpenseListScreen()));

class ExpenseListScreen extends StatelessWidget {
  const ExpenseListScreen({super.key});

  @override
  Widget build(BuildContext context) {
    // Part B: Dummy Data (Set to empty [] to test Part C)
    final List<Expense> expenses = [
      Expense(title: 'Groceries', amount: 250, date: 'Mar 12'),
      Expense(title: 'Internet Bill', amount: 55, date: 'Mar 12'),
      Expense(title: 'Water Bill', amount: 20, date: 'Mar 12'),
      Expense(title: 'Electric Bill', amount: 90, date: 'Mar 12'),
      Expense(title: 'Vet Checkup', amount: 68, date: 'Mar 12'),
    ];

    return Scaffold(
      appBar: AppBar(title: const Text('My Expenses')),
      // Part C: Conditional Rendering for Empty State
      body: expenses.isEmpty
          ? const EmptyState()
          : ListView.separated(
              padding: const EdgeInsets.all(12),
              itemCount: expenses.length,
              separatorBuilder: (ctx, index) => const SizedBox(height: 8),
              itemBuilder: (ctx, index) => ExpenseItem(expense: expenses[index]),
            ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {},
        child: const Icon(Icons.add),
      ),
    );
  }
}

// Part A: Reusable Expense Item UI
class ExpenseItem extends StatelessWidget {
  final Expense expense;

  const ExpenseItem({super.key, required this.expense});

  @override
  Widget build(BuildContext context) {
    return Card(
      elevation: 2,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(10)),
      child: ListTile(
        leading: CircleAvatar(
          backgroundColor: Colors.blue.shade100,
          child: const Icon(Icons.receipt_long, color: Colors.blue),
        ),
        title: Text(expense.title, style: const TextStyle(fontWeight: FontWeight.bold)),
        subtitle: Text(expense.date),
        trailing: Text(
          '\$${expense.amount.toStringAsFixed(2)}',
          style: const TextStyle(
            fontSize: 16,
            fontWeight: FontWeight.bold,
            color: Colors.green, // Fixed: Changed 'Colors.Green' to 'Colors.green'
          ),
        ),
      ),
    );
  }
}

// Part C: Empty State UI
class EmptyState extends StatelessWidget {
  const EmptyState({super.key});

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Icon(Icons.inbox, size: 80, color: Colors.grey.shade400),
          const SizedBox(height: 16),
          const Text(
            'No expenses yet',
            style: TextStyle(fontSize: 18, fontWeight: FontWeight.w500),
          ),
          const Text('Tap + to add one', style: TextStyle(color: Colors.grey)),
        ],
      ),
    );
  }
}




import 'package:flutter/material.dart';

// 1. Data Model
class Expense {
  final String title;
  final double amount;
  final String date;

  Expense({required this.title, required this.amount, required this.date});
}

void main() => runApp(const MaterialApp(home: ExpenseListScreen()));

class ExpenseListScreen extends StatelessWidget {
  const ExpenseListScreen({super.key});

  @override
  Widget build(BuildContext context) {
    // Make the expenses list empty to display the empty state
    final List<Expense> expenses = [];

    return Scaffold(
      appBar: AppBar(title: const Text('My Expenses')),
      // Part C: Conditional Rendering for Empty State
      body: expenses.isEmpty
          ? const EmptyState()
          : ListView.separated(
              padding: const EdgeInsets.all(12),
              itemCount: expenses.length,
              separatorBuilder: (ctx, index) => const SizedBox(height: 8),
              itemBuilder: (ctx, index) => ExpenseItem(expense: expenses[index]),
            ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {},
        child: const Icon(Icons.add),
      ),
    );
  }
}

// Part A: Reusable Expense Item UI
class ExpenseItem extends StatelessWidget {
  final Expense expense;

  const ExpenseItem({super.key, required this.expense});

  @override
  Widget build(BuildContext context) {
    return Card(
      elevation: 2,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(10)),
      child: ListTile(
        leading: CircleAvatar(
          backgroundColor: Colors.blue.shade100,
          child: const Icon(Icons.receipt_long, color: Colors.blue),
        ),
        title: Text(expense.title, style: const TextStyle(fontWeight: FontWeight.bold)),
        subtitle: Text(expense.date),
        trailing: Text(
          '\$${expense.amount.toStringAsFixed(2)}',
          style: const TextStyle(
            fontSize: 16,
            fontWeight: FontWeight.bold,
            color: Colors.green,
          ),
        ),
      ),
    );
  }
}

// Part C: Empty State UI
class EmptyState extends StatelessWidget {
  const EmptyState({super.key});

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Icon(Icons.inbox, size: 80, color: Colors.grey.shade400),
          const SizedBox(height: 16),
          const Text(
            'No expenses yet',
            style: TextStyle(fontSize: 18, fontWeight: FontWeight.w500),
          ),
          const Text('Tap + to add one', style: TextStyle(color: Colors.grey)),
        ],
      ),
    );
  }
}
