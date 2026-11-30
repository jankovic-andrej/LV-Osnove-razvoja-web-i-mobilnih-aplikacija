package com.example.lv5

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.Image
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Card
import androidx.compose.material3.CardDefaults
import androidx.compose.material3.Checkbox
import androidx.compose.material3.IconButton
import androidx.compose.material3.LinearProgressIndicator
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.MutableState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.example.lv5.ui.theme.Lv5Theme

data class Task(
    val id: Int,
    val title: String,
    val dueDate: String,
    var isDone: MutableState<Boolean> = mutableStateOf(false)
)

val taskList = listOf(
    Task(1, "Buy groceries", "Tomorrow"),
    Task(2, "Finish lab exercise", "Friday"),
    Task(3, "Call the dentist", "Next week"),
    Task(4, "Read Kotlin docs", "Monday"),
    Task(5, "Prepare for exam", "Next Tuesday"),
    Task(6, "Clean the apartment", "Saturday"),
    Task(7, "Pay the bills", "Today"),
    Task(8, "Gym workout", "Tomorrow"),
    Task(9, "Submit project report", "Wednesday"),
    Task(10, "Buy a birthday gift", "Thursday"),
    Task(11, "Walk the dog", "Today"),
    Task(12, "Update CV", "Next week"),
    Task(13, "Book train tickets", "Friday"),
    Task(14, "Watch lecture recording", "Tomorrow"),
    Task(15, "Fix Arduino circuit", "Sunday"),
    Task(16, "Meet study group", "Monday"),
    Task(17, "Do laundry", "Today"),
    Task(18, "Plan the weekend trip", "Thursday"),
    Task(19, "Backup laptop files", "Next week"),
    Task(20, "Renew library card", "In two weeks")
)

val TaskItemColor = Color(0xFFFCF3DC)
val TaskHeaderColor = Color(0xFFE1EEFA)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            Lv5Theme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    TaskListScreen(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}

@Composable
fun TaskItem(task: Task) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .clickable { task.isDone.value = !task.isDone.value },
        shape = RoundedCornerShape(16.dp),
        colors = CardDefaults.cardColors(containerColor = TaskItemColor)
    ) {
        Row(
            modifier = Modifier.padding(12.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Checkbox(
                checked = task.isDone.value,
                onCheckedChange = null
            )
            Spacer(modifier = Modifier.width(16.dp))
            Column {
                Text(text = task.title, fontSize = 18.sp)
                Text(text = "Due: ${task.dueDate}", fontSize = 16.sp)
            }
        }
    }
}

@Composable
fun TaskSummaryHeader(tasks: List<Task>) {
    val remaining = tasks.count { !it.isDone.value }
    val progress = if (tasks.isEmpty()) 0f
    else (tasks.size - remaining).toFloat() / tasks.size

    Card(
        modifier = Modifier.fillMaxWidth(),
        shape = RoundedCornerShape(16.dp),
        colors = CardDefaults.cardColors(containerColor = TaskHeaderColor)
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(text = "Today", fontSize = 22.sp, fontWeight = FontWeight.Bold)
            Spacer(modifier = Modifier.size(8.dp))
            Text(text = "$remaining tasks left", fontSize = 16.sp)
            Spacer(modifier = Modifier.size(12.dp))
            LinearProgressIndicator(
                progress = { progress },
                modifier = Modifier.fillMaxWidth()
            )
        }
    }
}

@Composable
fun TaskListScreen(modifier: Modifier = Modifier) {
    var query by remember { mutableStateOf("") }

    val visibleTasks = taskList.filter { task ->
        task.title.contains(query.trim(), ignoreCase = true)
    }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(horizontal = 16.dp)
    ) {
        Row(
            verticalAlignment = Alignment.CenterVertically,
            modifier = Modifier.padding(vertical = 8.dp)
        ) {
            Image(
                painter = painterResource(id = R.drawable.tasklist),
                contentDescription = "Task list icon",
                modifier = Modifier.size(48.dp)
            )
            Spacer(modifier = Modifier.width(8.dp))
            Text(
                text = "My Tasks",
                fontSize = 32.sp,
                fontWeight = FontWeight.Bold
            )
        }

        TaskSummaryHeader(tasks = taskList)

        Spacer(modifier = Modifier.size(16.dp))

        OutlinedTextField(
            value = query,
            onValueChange = { query = it },
            placeholder = { Text("Search tasks") },
            trailingIcon = {
                if (query.isNotEmpty()) {
                    IconButton(onClick = { query = "" }) {
                        Text("✕")
                    }
                }
            },
            singleLine = true,
            modifier = Modifier.fillMaxWidth()
        )

        Spacer(modifier = Modifier.size(12.dp))

        LazyColumn(
            contentPadding = PaddingValues(bottom = 16.dp),
            verticalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            items(visibleTasks, key = { it.id }) { task ->
                TaskItem(task = task)
            }
        }
    }
}

@Preview(showBackground = true)
@Composable
fun TaskListScreenPreview() {
    Lv5Theme {
        TaskListScreen()
    }
}
