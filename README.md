# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_22:32:33-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,695 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 22:32:33 | Urawa (Nilwala Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:20:18 | Panadugama (Nilwala Ganga) | 5.23 | 🟡 Alert | 0.045 | 🔺 Rising |
| 2026-12-04 22:15:59 | Magura (Kalu Ganga) | 4.55 | 🟡 Alert | -0.018 |  |
| 2026-12-04 22:13:40 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.09 | 🟡 Alert | 0.000 |  |
| 2026-12-04 22:10:20 | Putupaula (Kalu Ganga) | 1.23 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-04 22:10:04 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | -0.132 |  |
| 2026-12-04 22:08:29 | Giriulla (Maha Oya) | 1.58 | 🟢 Normal | -0.019 |  |
| 2026-12-04 22:06:58 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:06:22 | Pitabeddara (Nilwala Ganga) | 1.75 | 🟢 Normal | -0.067 |  |
| 2026-12-04 22:06:12 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:05:55 | Manampitiya (Mahaweli Ganga) | 2.20 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-04 22:05:46 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:05:11 | Badalgama (Maha Oya) | 2.88 | 🟢 Normal | -0.019 |  |
| 2026-12-04 22:05:11 | Thawalama (Gin Ganga) | 2.86 | 🟢 Normal | 0.262 | 🔺 Rising |
| 2026-12-04 22:05:10 | Hanwella (Kelani Ganga) | 1.99 | 🟢 Normal | -0.039 |  |
| 2026-12-04 22:05:09 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:05:02 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:04:30 | Thaldena (Mahaweli Ganga) | 1.37 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-04 22:04:28 | Horowpothana (Yan Oya) | 3.61 | 🟢 Normal | -0.034 |  |
| 2026-12-04 22:04:24 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | -0.029 |  |
| 2026-12-04 22:03:25 | Nagalagam Street (Kelani Ganga) | 0.73 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-04 22:03:15 | Moragaswewa (Deduru Oya) | 2.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 22:03:11 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-04 22:02:39 | Rathnapura (Kalu Ganga) | 1.69 | 🟢 Normal | -0.010 |  |
| 2026-12-04 22:02:30 | Nakkala (Kumbukkan Oya) | 1.53 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-04 22:02:27 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.012 |  |
| 2026-12-04 22:02:14 | Padiyathalawa (Maduru Oya) | 1.56 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-04 22:01:46 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:01:44 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:01:41 | Yaka Wewa (Ma Oya) | 0.83 | 🟢 Normal | -0.020 |  |
| 2026-12-04 22:01:26 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:01:25 | Siyambalanduwa (Heda Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:00:17 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.047 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 22:20:18 | Panadugama (Nilwala Ganga) | 5.23 | 🟡 Alert | 0.045 | 🔺 Rising |
| 2026-12-04 22:03:11 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-04 22:13:40 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.09 | 🟡 Alert | 0.000 |  |
| 2026-12-04 22:15:59 | Magura (Kalu Ganga) | 4.55 | 🟡 Alert | -0.018 |  |
| 2026-12-04 22:05:11 | Thawalama (Gin Ganga) | 2.86 | 🟢 Normal | 0.262 | 🔺 Rising |
| 2026-12-04 22:05:55 | Manampitiya (Mahaweli Ganga) | 2.20 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-04 22:02:30 | Nakkala (Kumbukkan Oya) | 1.53 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-04 21:01:06 | Peradeniya (Mahaweli Ganga) | 2.62 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-04 18:02:27 | Weraganthota (Mahaweli Ganga) | -1.82 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-04 22:02:14 | Padiyathalawa (Maduru Oya) | 1.56 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-04 22:03:25 | Nagalagam Street (Kelani Ganga) | 0.73 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-04 22:00:17 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-04 20:15:26 | Baddegama (Gin Ganga) | 2.98 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-04 22:04:30 | Thaldena (Mahaweli Ganga) | 1.37 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-04 22:10:20 | Putupaula (Kalu Ganga) | 1.23 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-04 22:03:15 | Moragaswewa (Deduru Oya) | 2.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 22:01:46 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:06:39 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:05:46 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:05:09 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:01:44 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:05:02 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:01:25 | Siyambalanduwa (Heda Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:06:12 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:05:53 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:02 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:32:33 | Urawa (Nilwala Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:01:26 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:06:58 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:02:39 | Rathnapura (Kalu Ganga) | 1.69 | 🟢 Normal | -0.010 |  |
| 2026-12-04 22:02:27 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.012 |  |
| 2026-12-04 22:08:29 | Giriulla (Maha Oya) | 1.58 | 🟢 Normal | -0.019 |  |
| 2026-12-04 22:05:11 | Badalgama (Maha Oya) | 2.88 | 🟢 Normal | -0.019 |  |
| 2026-12-04 22:01:41 | Yaka Wewa (Ma Oya) | 0.83 | 🟢 Normal | -0.020 |  |
| 2026-12-04 22:04:24 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | -0.029 |  |
| 2026-12-04 22:04:28 | Horowpothana (Yan Oya) | 3.61 | 🟢 Normal | -0.034 |  |
| 2026-12-04 22:05:10 | Hanwella (Kelani Ganga) | 1.99 | 🟢 Normal | -0.039 |  |
| 2026-12-04 22:06:22 | Pitabeddara (Nilwala Ganga) | 1.75 | 🟢 Normal | -0.067 |  |
| 2026-12-04 22:10:04 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | -0.132 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)