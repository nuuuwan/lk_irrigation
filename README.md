# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_05:31:44-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,359 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 05:31:44 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -0.008 |  |
| 2026-12-01 05:27:59 | Thalgahagoda (Nilwala Ganga) | 1.35 | 🟢 Normal | -0.042 |  |
| 2026-12-01 05:24:08 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | -0.008 |  |
| 2026-12-01 05:14:41 | Baddegama (Gin Ganga) | 1.97 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-01 05:10:00 | Putupaula (Kalu Ganga) | 1.05 | 🟢 Normal | -0.038 |  |
| 2026-12-01 05:09:30 | Panadugama (Nilwala Ganga) | 4.90 | 🟢 Normal | -0.036 |  |
| 2026-12-01 05:08:34 | Magura (Kalu Ganga) | 2.82 | 🟢 Normal | -0.169 |  |
| 2026-12-01 05:08:18 | Siyambalanduwa (Heda Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:07:25 | Hanwella (Kelani Ganga) | 1.69 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-01 05:07:06 | Nakkala (Kumbukkan Oya) | 0.82 | 🟢 Normal | -0.009 |  |
| 2026-12-01 05:06:15 | Rathnapura (Kalu Ganga) | 1.76 | 🟢 Normal | -0.072 |  |
| 2026-12-01 05:05:45 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-01 05:05:35 | Pitabeddara (Nilwala Ganga) | 1.43 | 🟢 Normal | -0.009 |  |
| 2026-12-01 05:05:29 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:05:15 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:04:43 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | -0.047 |  |
| 2026-12-01 05:04:38 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:03:57 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.005 |  |
| 2026-12-01 05:03:23 | Badalgama (Maha Oya) | 2.71 | 🟢 Normal | -0.010 |  |
| 2026-12-01 05:03:09 | Horowpothana (Yan Oya) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:03:02 | Thawalama (Gin Ganga) | 2.12 | 🟢 Normal | -0.151 |  |
| 2026-12-01 05:02:56 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:02:56 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:02:48 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:02:20 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:02:13 | Urawa (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.023 |  |
| 2026-12-01 05:01:35 | Peradeniya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.088 |  |
| 2026-12-01 05:01:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.55 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-01 05:01:25 | Manampitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-01 05:01:24 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:01:14 | Ellagawa (Kalu Ganga) | 5.46 | 🟢 Normal | -0.010 |  |
| 2026-12-01 05:00:12 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 18:00:20 | Weraganthota (Mahaweli Ganga) | -2.35 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-01 05:05:45 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-01 05:01:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.55 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-01 05:07:25 | Hanwella (Kelani Ganga) | 1.69 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-01 05:14:41 | Baddegama (Gin Ganga) | 1.97 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-01 04:02:38 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-01 04:02:57 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:00:12 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:02:56 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:05:15 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:03:09 | Horowpothana (Yan Oya) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:15 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:02:48 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:02:56 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:01:24 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:08:18 | Siyambalanduwa (Heda Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:04:38 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:05:29 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:03:57 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.005 |  |
| 2026-12-01 05:31:44 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -0.008 |  |
| 2026-12-01 05:24:08 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | -0.008 |  |
| 2026-12-01 05:07:06 | Nakkala (Kumbukkan Oya) | 0.82 | 🟢 Normal | -0.009 |  |
| 2026-12-01 05:05:35 | Pitabeddara (Nilwala Ganga) | 1.43 | 🟢 Normal | -0.009 |  |
| 2026-12-01 05:03:23 | Badalgama (Maha Oya) | 2.71 | 🟢 Normal | -0.010 |  |
| 2026-12-01 05:01:14 | Ellagawa (Kalu Ganga) | 5.46 | 🟢 Normal | -0.010 |  |
| 2026-12-01 03:00:19 | Padiyathalawa (Maduru Oya) | 0.41 | 🟢 Normal | -0.010 |  |
| 2026-12-01 05:01:25 | Manampitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:00:44 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-01 05:02:13 | Urawa (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.023 |  |
| 2026-12-01 05:09:30 | Panadugama (Nilwala Ganga) | 4.90 | 🟢 Normal | -0.036 |  |
| 2026-12-01 05:10:00 | Putupaula (Kalu Ganga) | 1.05 | 🟢 Normal | -0.038 |  |
| 2026-12-01 05:27:59 | Thalgahagoda (Nilwala Ganga) | 1.35 | 🟢 Normal | -0.042 |  |
| 2026-12-01 05:04:43 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | -0.047 |  |
| 2026-12-01 05:06:15 | Rathnapura (Kalu Ganga) | 1.76 | 🟢 Normal | -0.072 |  |
| 2026-12-01 04:02:23 | Moragaswewa (Deduru Oya) | 0.72 | 🟢 Normal | -0.079 |  |
| 2026-12-01 05:01:35 | Peradeniya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.088 |  |
| 2026-12-01 05:03:02 | Thawalama (Gin Ganga) | 2.12 | 🟢 Normal | -0.151 |  |
| 2026-12-01 05:08:34 | Magura (Kalu Ganga) | 2.82 | 🟢 Normal | -0.169 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)