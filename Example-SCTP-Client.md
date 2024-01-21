```c++
#include <client/sample.hpp>

using namespace std;
using namespace awh;

class Client {
	private:
		const fmk_t * _fmk;
		const log_t * _log;
	private:
		client::sample_t * _sample;
	public:

		void active(const client::sample_t::mode_t mode){
			this->_log->print("%s client", log_t::flag_t::INFO, (mode == client::sample_t::mode_t::CONNECT ? "Connect" : "Disconnect"));

			if(mode == client::sample_t::mode_t::CONNECT){
				const string message = "Hello World!!!";

				this->_sample->send(message.data(), message.size());
			}
		}

		void message(const vector <char> & buffer){
			const string message(buffer.begin(), buffer.end());
			
			this->_log->print("%s", log_t::flag_t::INFO, message.c_str());
			
			this->_sample->stop();
		}
	public:
		Client(const fmk_t * fmk, const log_t * log, client::sample_t * sample) : _fmk(fmk), _log(log), _sample(sample) {}
};

int main(int argc, char * argv[]){
	fmk_t fmk;
	log_t log(&fmk);
	dns_t dns(&fmk, &log);

	client::core_t core(&dns, &fmk, &log);
	client::sample_t sample(&core, &fmk, &log);
	Client executor(&fmk, &log, &sample);

	log.name("SCTP Client");
	log.format("%H:%M:%S %d.%m.%Y");

	sample.mode({
		// client::sample_t::flag_t::NOT_INFO,
		client::sample_t::flag_t::WAIT_MESS,
	});
	core.verifySSL(false);

	core.sonet(awh::scheme_t::sonet_t::SCTP);
	core.certificate("./ca/certs/client-cert.pem", "./ca/certs/client-key.pem");

	sample.init(2222, "127.0.0.1");

	sample.callback <void (const vector <char> &)> ("message", std::bind(&Client::message, &executor, _1));
	sample.callback <void (const client::sample_t::mode_t)> ("active", std::bind(&Client::active, &executor, _1));

	sample.start();

	return 0;
}
```