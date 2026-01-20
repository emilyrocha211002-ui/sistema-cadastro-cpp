main.cpp
#include <iostream>
#include <vector>
#include <fstream>
#include <string>

using namespace std;

struct Usuario {
    string nome;
    int idade;
};

void cadastrarUsuario(vector<Usuario>& usuarios) {
    Usuario u;
    cout << "Nome: ";
    cin.ignore();
    getline(cin, u.nome);
    cout << "Idade: ";
    cin >> u.idade;

    usuarios.push_back(u);
    cout << "Usuario cadastrado com sucesso!\n";
}

void listarUsuarios(const vector<Usuario>& usuarios) {
    if (usuarios.empty()) {
        cout << "Nenhum usuario cadastrado.\n";
        return;
    }

    for (size_t i = 0; i < usuarios.size(); i++) {
        cout << i + 1 << " - Nome: " << usuarios[i].nome
             << " | Idade: " << usuarios[i].idade << endl;
    }
}

void salvarEmArquivo(const vector<Usuario>& usuarios) {
    ofstream arquivo("usuarios.txt");

    for (const auto& u : usuarios) {
        arquivo << u.nome << "," << u.idade << endl;
    }

    arquivo.close();
    cout << "Dados salvos em usuarios.txt\n";
}

int main() {
    vector<Usuario> usuarios;
    int opcao;

    do {
        cout << "\n=== Sistema de Cadastro ===\n";
        cout << "1 - Cadastrar usuario\n";
        cout << "2 - Listar usuarios\n";
        cout << "3 - Salvar em arquivo\n";
        cout << "0 - Sair\n";
        cout << "Opcao: ";
        cin >> opcao;

        switch (opcao) {
            case 1:
                cadastrarUsuario(usuarios);
                break;
            case 2:
                listarUsuarios(usuarios);
                break;
            case 3:
                salvarEmArquivo(usuarios);
                break;
            case 0:
                cout << "Encerrando...\n";
                break;
            default:
                cout << "Opcao invalida!\n";
        }
    } while (opcao != 0);

    return 0;
}
