# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_05:20:39-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,339 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 05:20:39 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.160 |  |
| 2026-12-30 05:18:17 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.017 |  |
| 2026-12-30 05:18:15 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-30 05:12:14 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | -2.769 |  |
| 2026-12-30 05:11:32 | Horowpothana (Yan Oya) | 2.62 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-30 05:11:09 | Deraniyagala (Kelani Ganga) | 0.76 | 🟢 Normal | -2.769 |  |
| 2026-12-30 05:09:59 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-30 05:09:50 | Rathnapura (Kalu Ganga) | 1.70 | 🟢 Normal | 0.217 | 🔺 Rising |
| 2026-12-30 05:09:47 | Urawa (Nilwala Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 05:09:18 | Urawa (Nilwala Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 05:08:09 | Dunamale (Aththanagalu Oya) | 1.92 | 🟢 Normal | -0.027 |  |
| 2026-12-30 05:07:21 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-30 05:06:09 | Magura (Kalu Ganga) | 1.96 | 🟢 Normal | -0.039 |  |
| 2026-12-30 05:06:02 | Wellawaya (Kirindi Oya) | 2.25 | 🟢 Normal | -0.603 |  |
| 2026-12-30 05:05:55 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | -0.011 |  |
| 2026-12-30 05:05:47 | Thaldena (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.271 |  |
| 2026-12-30 05:05:31 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-30 05:05:09 | Thanamalwila (Kirindi Oya) | 2.13 | 🟢 Normal | 0.129 | 🔺 Rising |
| 2026-12-30 05:05:04 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-30 05:04:41 | Horowpothana (Yan Oya) | 2.61 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-30 05:04:40 | Horowpothana (Yan Oya) | 2.59 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-30 05:04:27 | Siyambalanduwa (Heda Oya) | 3.11 | 🟢 Normal | -0.509 |  |
| 2026-12-30 05:03:52 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 05:03:36 | Hanwella (Kelani Ganga) | 2.03 | 🟢 Normal | 0.244 | 🔺 Rising |
| 2026-12-30 05:02:43 | Nakkala (Kumbukkan Oya) | 2.40 | 🟢 Normal | 2.091 | 🔺 Rising |
| 2026-12-30 05:02:33 | Norwood (Kelani Ganga) | 0.91 | 🟢 Normal | -0.011 |  |
| 2026-12-30 05:02:32 | Padiyathalawa (Maduru Oya) | 1.13 | 🟢 Normal | 0.005 |  |
| 2026-12-30 05:02:31 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-30 05:02:12 | Moraketiya (Walawe Ganga) | 3.41 | 🟡 Alert | 0.416 | 🔺 Rising |
| 2026-12-30 05:02:01 | Kithulgala (Kelani Ganga) | 1.30 | 🟢 Normal | -0.512 |  |
| 2026-12-30 05:02:00 | Glencourse (Kelani Ganga) | 10.63 | 🟢 Normal | -0.143 |  |
| 2026-12-30 05:01:51 | Manampitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-30 05:01:42 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | -0.005 |  |
| 2026-12-30 05:01:30 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | -0.010 |  |
| 2026-12-30 05:01:14 | Moragaswewa (Deduru Oya) | 0.91 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-30 05:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.325 |  |
| 2026-12-30 05:00:41 | Peradeniya (Mahaweli Ganga) | 2.13 | 🟢 Normal | 0.041 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 05:02:12 | Moraketiya (Walawe Ganga) | 3.41 | 🟡 Alert | 0.416 | 🔺 Rising |
| 2026-12-30 05:02:43 | Nakkala (Kumbukkan Oya) | 2.40 | 🟢 Normal | 2.091 | 🔺 Rising |
| 2026-12-30 03:08:59 | Kuda Oya (Kirindi Oya) | 2.44 | 🟢 Normal | 0.315 | 🔺 Rising |
| 2026-12-30 05:03:36 | Hanwella (Kelani Ganga) | 2.03 | 🟢 Normal | 0.244 | 🔺 Rising |
| 2026-12-30 05:09:50 | Rathnapura (Kalu Ganga) | 1.70 | 🟢 Normal | 0.217 | 🔺 Rising |
| 2026-12-30 05:05:09 | Thanamalwila (Kirindi Oya) | 2.13 | 🟢 Normal | 0.129 | 🔺 Rising |
| 2026-12-30 05:18:15 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-30 04:01:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-30 05:11:32 | Horowpothana (Yan Oya) | 2.62 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-30 05:01:14 | Moragaswewa (Deduru Oya) | 0.91 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-30 05:05:31 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-30 05:00:41 | Peradeniya (Mahaweli Ganga) | 2.13 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-29 18:01:37 | Galgamuwa (Mee Oya) | 0.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 05:03:52 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 05:09:59 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-30 05:07:21 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-30 05:02:32 | Padiyathalawa (Maduru Oya) | 1.13 | 🟢 Normal | 0.005 |  |
| 2026-12-30 05:05:04 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-30 05:01:51 | Manampitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:07:48 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-30 05:09:47 | Urawa (Nilwala Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 05:01:42 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | -0.005 |  |
| 2026-12-30 05:02:31 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-30 05:01:30 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | -0.010 |  |
| 2026-12-30 05:02:33 | Norwood (Kelani Ganga) | 0.91 | 🟢 Normal | -0.011 |  |
| 2026-12-30 05:05:55 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | -0.011 |  |
| 2026-12-30 05:18:17 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.017 |  |
| 2026-12-30 04:09:33 | Baddegama (Gin Ganga) | 1.56 | 🟢 Normal | -0.019 |  |
| 2026-12-30 05:08:09 | Dunamale (Aththanagalu Oya) | 1.92 | 🟢 Normal | -0.027 |  |
| 2026-12-30 05:06:09 | Magura (Kalu Ganga) | 1.96 | 🟢 Normal | -0.039 |  |
| 2026-12-29 18:00:13 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-30 05:02:00 | Glencourse (Kelani Ganga) | 10.63 | 🟢 Normal | -0.143 |  |
| 2026-12-30 05:20:39 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.160 |  |
| 2026-12-30 05:05:47 | Thaldena (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.271 |  |
| 2026-12-30 05:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.325 |  |
| 2026-12-30 05:04:27 | Siyambalanduwa (Heda Oya) | 3.11 | 🟢 Normal | -0.509 |  |
| 2026-12-30 05:02:01 | Kithulgala (Kelani Ganga) | 1.30 | 🟢 Normal | -0.512 |  |
| 2026-12-30 05:06:02 | Wellawaya (Kirindi Oya) | 2.25 | 🟢 Normal | -0.603 |  |
| 2026-12-30 05:12:14 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | -2.769 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)