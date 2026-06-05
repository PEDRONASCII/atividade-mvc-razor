# AtividadeMVC
cat > Controllers/ProdutoController.cs << 'EOF'
using Microsoft.AspNetCore.Mvc;

public class ProdutoController : Controller
{
    public IActionResult Index()
    {
        var produtos = new List<string> { "Notebook", "Mouse", "Teclado", "Monitor", "Headset" };
        var precos = new List<double> { 3500.00, 80.00, 150.00, 900.00, 95.00 };
        ViewBag.Produtos = produtos;
        ViewBag.Precos = precos;
        return View();
    }
}
EOF