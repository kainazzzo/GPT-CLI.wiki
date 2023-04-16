# Introducing the New Embed Command for GPT

I am excited to announce the new embed command for GPT, which allows you to create embeddings for data redirected via STDIN. This powerful feature enables you to include context via embeddings, providing data outside of where and when the official OpenAI models are trained. In this blog post, we will showcase the embed command and its options, along with some examples of how to include context via embeddings.

## The Embed Command and Its Options

The embed command has one primary option: `--chunk-size`. This option allows you to specify the size to chunk down text into embeddable documents. The default value is 1024.

```bash
# Load a file redirected to STDIN and output embedding to STDOUT
gpt embed --chunk-size 1024 < input.txt

# or pipe output from other commands into STDIN.
# Strip html tags from a web GET request, and save an embedding to input.dat
curl http://weburl | sed 's/<[^>]\+>/ /g' | gpt embed > input.dat
```

The `--file` option is used to load previously saved embeddings while prompting. It is not used as a parameter for the embed command itself.

```bash
# Start a chat with a previously created embed as context
gpt chat --file embed.dat

# Generate a completion for a single prompt with embed.dat as context
gpt --file embed.dat --prompt="prompt here"

# Edit a file with a single prompt using an embedding as context
gpt embed python_latestdocs.txt
gpt --file python_latestdocs.dat --prompt="Convert to python" < Program.cs
# In this example, you can see how you might load a new document as context, while providing the full text of another document for editing purposes
```

## Examples of including context via embeddings

Here are some examples of how you can include context via embeddings to enhance your GPT experience:

1. **Embed a news article for summarization:**

   First, create an embedding for the news article:

   ```bash
   cat news_article.txt | gpt embed --chunk-size 512 > embed.dat
   ```

   Then, use the embedding to generate a summary:

   ```bash
   gpt --model "gpt-4" --file embed.dat --prompt="Write a summary of the news article." > summary.txt
   ```

2. **Embed a product description for generating a marketing slogan:**

   Create an embedding for the product description:

   ```bash
   cat product_description.txt | gpt embed --chunk-size 1024 > embed.dat
   ```

   Use the embedding to generate a marketing slogan:

   ```bash
   gpt --file embed.dat --prompt="Create a catchy marketing slogan for the product." > slogan.txt
   ```

3. **Embed a movie script for generating a movie review:**

   Create an embedding for the movie script:

   ```bash
   cat movie_script.txt | gpt embed --chunk-size 1024 > embed.dat
   ```

   Use the embedding to generate a movie review:

   ```bash
   gpt --file embed.dat --prompt="Write a movie review based on the script." > review.txt
   ```

4. **Embed a research paper for generating a simplified explanation:**

   Create an embedding for the research paper:

   ```bash
   cat research_paper.txt | gpt embed --chunk-size 1024 > embed.dat
   ```

   Use the embedding to generate a simplified explanation:

   ```bash
   gpt --file embed.dat --prompt="Explain the research paper in simple terms." > explanation.txt
   ```

5. **Embed a recipe for generating a list of alternative ingredients:**

   Create an embedding for the recipe:

   ```bash
   cat recipe.txt | gpt embed --chunk-size 1024 > embed.dat
   ```

   Use the embedding to generate a list of alternative ingredients:

   ```bash
   gpt --file embed.dat --prompt="List some alternative ingredients for the recipe." > alternatives.txt
   ```

6. **Embed a user manual for generating troubleshooting tips:**

   Create an embedding for the user manual:

   ```bash
   cat user_manual.txt | gpt embed --chunk-size 1024 > embed.dat
   ```

   Use the embedding to generate troubleshooting tips:

   ```bash
   gpt --file embed.dat --prompt="Provide troubleshooting tips for the device." > tips.txt
   ```

7. **Embed a historical event for generating a fictional story:**

   Create an embedding for the historical event:

   ```bash
   cat historical_event.txt | gpt embed --chunk-size 1024 > embed.dat
   ```

   Use the embedding to generate a fictional story:

   ```bash
   gpt --file embed.dat --prompt="Write a fictional story based on the historical event." > story.txt
   ```

8. **Embed a list of facts for generating a trivia quiz:**

   Create an embedding for the list of facts:

   ```bash
   cat facts.txt | gpt embed --chunk-size 1024 > embed.dat
   ```

   Use the embedding to generate a trivia quiz:

   ```bash
   gpt --file embed.dat --prompt="Create a trivia quiz based on the facts." > quiz.txt
   ```
9. **Embed a scientific article for generating a list of potential applications:**

   Create an embedding for the scientific article:

   ```bash
   cat scientific_article.txt | gpt embed --chunk-size 1024 > embed.dat
   ```

   Use the embedding to generate a list of potential applications:

   ```bash
   gpt --file embed.dat --prompt="List potential applications of the findings in the scientific article." > applications.txt
   ```

10. **Crawl a directory for .cs files and blog about the code:**

```bash
find . -name "*.cs" -exec cat {} \; > combined_source_files.txt
gpt embed > embed.dat < combined_source_files.txt
gpt --file embed.dat --prompt="Write a blog post in markdown format explaining the details of (specific topic about code in the embedded context)" > blog_post.md
```

**Alternatively, you can use `gpt chat` with the embed.dat file, and have a conversation about the source code:**

```bash
gpt chat --file embed.dat
```


Embedding context via GPT can greatly enhance the user experience by allowing for more personalized and efficient generation of content. From summarizing news articles to generating marketing slogans, to writing blog posts and wiki articles, there are a variety of ways to utilize embeddings to improve productivity and creativity. By following the examples provided in this post, users can explore the full potential of GPT and discover new ways to incorporate embeddings into their workflow.