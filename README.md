# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_23:17:49-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,630 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 23:17:49 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:13:04 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:09:32 | Horowpothana (Yan Oya) | 3.97 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-05 23:09:15 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:08:34 | Baddegama (Gin Ganga) | 2.42 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-05 23:08:33 | Rathnapura (Kalu Ganga) | 1.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 23:07:35 | Putupaula (Kalu Ganga) | 1.25 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-05 23:07:08 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:06:43 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.049 |  |
| 2026-12-05 23:05:58 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:05:18 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-05 23:05:10 | Thawalama (Gin Ganga) | 2.33 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-05 23:04:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.72 | 🟢 Normal | -0.024 |  |
| 2026-12-05 23:04:30 | Urawa (Nilwala Ganga) | 1.28 | 🟢 Normal | -0.123 |  |
| 2026-12-05 23:04:18 | Pitabeddara (Nilwala Ganga) | 1.92 | 🟢 Normal | -0.029 |  |
| 2026-12-05 23:03:51 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-05 23:03:48 | Manampitiya (Mahaweli Ganga) | 3.30 | 🟡 Alert | 0.067 | 🔺 Rising |
| 2026-12-05 23:03:28 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:03:22 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-05 23:03:10 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:02:59 | Magura (Kalu Ganga) | 2.32 | 🟢 Normal | -0.033 |  |
| 2026-12-05 23:02:54 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:02:46 | Moragaswewa (Deduru Oya) | 3.26 | 🟢 Normal | 1.139 | 🔺 Rising |
| 2026-12-05 23:02:45 | Panadugama (Nilwala Ganga) | 5.12 | 🟡 Alert | -0.010 |  |
| 2026-12-05 23:02:45 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 23:02:40 | Padiyathalawa (Maduru Oya) | 3.80 | 🟢 Normal | -0.202 |  |
| 2026-12-05 23:02:27 | Hanwella (Kelani Ganga) | 1.70 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-05 23:02:19 | Peradeniya (Mahaweli Ganga) | 3.23 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2026-12-05 23:01:46 | Nakkala (Kumbukkan Oya) | 1.97 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 23:01:30 | Giriulla (Maha Oya) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:01:28 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:01:28 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 23:01:15 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 23:00:26 | Glencourse (Kelani Ganga) | 9.98 | 🟢 Normal | 0.032 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 23:03:48 | Manampitiya (Mahaweli Ganga) | 3.30 | 🟡 Alert | 0.067 | 🔺 Rising |
| 2026-12-05 22:03:26 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 23:02:45 | Panadugama (Nilwala Ganga) | 5.12 | 🟡 Alert | -0.010 |  |
| 2026-12-05 18:04:04 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 1.410 | 🔺 Rising |
| 2026-12-05 23:02:46 | Moragaswewa (Deduru Oya) | 3.26 | 🟢 Normal | 1.139 | 🔺 Rising |
| 2026-12-05 23:02:19 | Peradeniya (Mahaweli Ganga) | 3.23 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2026-12-05 23:05:18 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-05 23:05:10 | Thawalama (Gin Ganga) | 2.33 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-05 23:09:32 | Horowpothana (Yan Oya) | 3.97 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-05 23:03:51 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-05 23:02:27 | Hanwella (Kelani Ganga) | 1.70 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-05 23:00:26 | Glencourse (Kelani Ganga) | 9.98 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-05 23:07:35 | Putupaula (Kalu Ganga) | 1.25 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-05 23:01:46 | Nakkala (Kumbukkan Oya) | 1.97 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 23:08:34 | Baddegama (Gin Ganga) | 2.42 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-05 23:03:22 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-05 23:01:28 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 23:01:15 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 23:02:45 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 23:08:33 | Rathnapura (Kalu Ganga) | 1.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 23:07:08 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:13:04 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 22:01:38 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:01:30 | Giriulla (Maha Oya) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:02:54 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:09:15 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:03:28 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:03:10 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:05:58 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:17:49 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:01:28 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 23:04:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.72 | 🟢 Normal | -0.024 |  |
| 2026-12-05 23:04:18 | Pitabeddara (Nilwala Ganga) | 1.92 | 🟢 Normal | -0.029 |  |
| 2026-12-05 23:02:59 | Magura (Kalu Ganga) | 2.32 | 🟢 Normal | -0.033 |  |
| 2026-12-05 23:06:43 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.049 |  |
| 2026-12-05 23:04:30 | Urawa (Nilwala Ganga) | 1.28 | 🟢 Normal | -0.123 |  |
| 2026-12-05 23:02:40 | Padiyathalawa (Maduru Oya) | 3.80 | 🟢 Normal | -0.202 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)