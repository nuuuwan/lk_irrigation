# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_11:30:05-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,172 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 11:30:05 | Moragaswewa (Deduru Oya) | 2.43 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-05 11:13:26 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:12:56 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:10:30 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-05 11:09:38 | Baddegama (Gin Ganga) | 2.76 | 🟢 Normal | -0.042 |  |
| 2026-12-05 11:09:08 | Horowpothana (Yan Oya) | 3.14 | 🟢 Normal | -0.040 |  |
| 2026-12-05 11:08:37 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 11:08:29 | Magura (Kalu Ganga) | 3.42 | 🟢 Normal | -0.150 |  |
| 2026-12-05 11:07:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.09 | 🟡 Alert | -0.009 |  |
| 2026-12-05 11:07:15 | Galgamuwa (Mee Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:07:12 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-05 11:06:49 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-05 11:05:45 | Badalgama (Maha Oya) | 2.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:05:38 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:05:36 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 11:05:26 | Manampitiya (Mahaweli Ganga) | 2.38 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-05 11:05:24 | Peradeniya (Mahaweli Ganga) | 2.67 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-05 11:05:07 | Siyambalanduwa (Heda Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:05:05 | Siyambalanduwa (Heda Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:04:57 | Panadugama (Nilwala Ganga) | 4.72 | 🟢 Normal | -0.040 |  |
| 2026-12-05 11:04:49 | Weraganthota (Mahaweli Ganga) | -0.87 | 🟢 Normal | -0.104 |  |
| 2026-12-05 11:04:47 | Thawalama (Gin Ganga) | 2.18 | 🟢 Normal | -0.032 |  |
| 2026-12-05 11:04:43 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-05 11:04:17 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-05 11:04:15 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-05 11:04:12 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.269 | 🔺 Rising |
| 2026-12-05 11:04:05 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:03:58 | Hanwella (Kelani Ganga) | 1.81 | 🟢 Normal | -0.029 |  |
| 2026-12-05 11:03:52 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.082 |  |
| 2026-12-05 11:02:54 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | -0.020 |  |
| 2026-12-05 11:02:51 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | -0.020 |  |
| 2026-12-05 11:02:40 | Nakkala (Kumbukkan Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-05 11:02:38 | Pitabeddara (Nilwala Ganga) | 1.48 | 🟢 Normal | -0.038 |  |
| 2026-12-05 11:02:21 | Ellagawa (Kalu Ganga) | 5.48 | 🟢 Normal | -0.040 |  |
| 2026-12-05 11:02:18 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:02:12 | Rathnapura (Kalu Ganga) | 1.62 | 🟢 Normal | -0.056 |  |
| 2026-12-05 11:01:46 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:01:37 | Thanthirimale (Malwathu Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-12-05 11:01:10 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:00:24 | Putupaula (Kalu Ganga) | 1.20 | 🟢 Normal | 0.025 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 11:08:37 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 11:07:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.09 | 🟡 Alert | -0.009 |  |
| 2026-12-05 11:04:12 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.269 | 🔺 Rising |
| 2026-12-05 11:05:26 | Manampitiya (Mahaweli Ganga) | 2.38 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-05 11:05:24 | Peradeniya (Mahaweli Ganga) | 2.67 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-05 11:04:15 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-05 11:10:30 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-05 11:04:17 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-05 11:06:49 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-05 11:00:24 | Putupaula (Kalu Ganga) | 1.20 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-05 11:05:36 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 11:30:05 | Moragaswewa (Deduru Oya) | 2.43 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-05 11:02:18 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:01:46 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:07:15 | Galgamuwa (Mee Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:04:05 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:01:10 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:12:56 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:05:07 | Siyambalanduwa (Heda Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:05:38 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:05:45 | Badalgama (Maha Oya) | 2.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:13:26 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-05 11:07:12 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-05 11:04:43 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-05 11:02:40 | Nakkala (Kumbukkan Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-05 11:01:37 | Thanthirimale (Malwathu Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-12-05 11:02:54 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | -0.020 |  |
| 2026-12-05 11:02:51 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | -0.020 |  |
| 2026-12-05 11:03:58 | Hanwella (Kelani Ganga) | 1.81 | 🟢 Normal | -0.029 |  |
| 2026-12-05 11:04:47 | Thawalama (Gin Ganga) | 2.18 | 🟢 Normal | -0.032 |  |
| 2026-12-05 11:02:38 | Pitabeddara (Nilwala Ganga) | 1.48 | 🟢 Normal | -0.038 |  |
| 2026-12-05 11:02:21 | Ellagawa (Kalu Ganga) | 5.48 | 🟢 Normal | -0.040 |  |
| 2026-12-05 11:09:08 | Horowpothana (Yan Oya) | 3.14 | 🟢 Normal | -0.040 |  |
| 2026-12-05 11:04:57 | Panadugama (Nilwala Ganga) | 4.72 | 🟢 Normal | -0.040 |  |
| 2026-12-05 11:09:38 | Baddegama (Gin Ganga) | 2.76 | 🟢 Normal | -0.042 |  |
| 2026-12-05 11:02:12 | Rathnapura (Kalu Ganga) | 1.62 | 🟢 Normal | -0.056 |  |
| 2026-12-05 11:03:52 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.082 |  |
| 2026-12-05 11:04:49 | Weraganthota (Mahaweli Ganga) | -0.87 | 🟢 Normal | -0.104 |  |
| 2026-12-05 11:08:29 | Magura (Kalu Ganga) | 3.42 | 🟢 Normal | -0.150 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)