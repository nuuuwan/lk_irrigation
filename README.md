# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_21:02:57-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,368 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **17** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 21:02:57 | Thalgahagoda (Nilwala Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-26 21:02:40 | Giriulla (Maha Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:02:16 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-26 21:02:07 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.021 |  |
| 2026-12-26 21:02:03 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:01:50 | Magura (Kalu Ganga) | 2.05 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-26 21:01:38 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:01:34 | Ellagawa (Kalu Ganga) | 4.97 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:01:21 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:01:09 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.111 |  |
| 2026-12-26 21:00:55 | Siyambalanduwa (Heda Oya) | 1.53 | 🟢 Normal | -0.081 |  |
| 2026-12-26 21:00:37 | Moragaswewa (Deduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:00:22 | Nakkala (Kumbukkan Oya) | 1.69 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-26 21:00:10 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 20:22:48 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-26 20:20:33 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 20:10:42 | Manampitiya (Mahaweli Ganga) | 3.42 | 🟡 Alert | -0.039 |  |
| 2026-12-26 20:04:36 | Thawalama (Gin Ganga) | 2.30 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2026-12-26 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.65 | 🟢 Normal | 0.193 | 🔺 Rising |
| 2026-12-26 20:03:20 | Rathnapura (Kalu Ganga) | 1.84 | 🟢 Normal | 0.155 | 🔺 Rising |
| 2026-12-26 20:10:59 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.58 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-26 21:00:22 | Nakkala (Kumbukkan Oya) | 1.69 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-26 20:03:26 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-26 20:02:58 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 21:01:50 | Magura (Kalu Ganga) | 2.05 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-26 17:11:31 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 21:00:10 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:00:37 | Moragaswewa (Deduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:02:03 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:02:40 | Giriulla (Maha Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-26 20:02:10 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-26 20:14:38 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 20:02:19 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:01:34 | Ellagawa (Kalu Ganga) | 4.97 | 🟢 Normal | 0.000 |  |
| 2026-12-26 20:04:20 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-26 20:02:51 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 20:02:25 | Dunamale (Aththanagalu Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-26 20:02:10 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:02:14 | Thanthirimale (Malwathu Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 20:22:48 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:01:21 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 21:01:38 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-26 20:09:36 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | -0.009 |  |
| 2026-12-26 21:02:57 | Thalgahagoda (Nilwala Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-26 20:04:29 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | -0.010 |  |
| 2026-12-26 20:05:47 | Glencourse (Kelani Ganga) | 8.86 | 🟢 Normal | -0.019 |  |
| 2026-12-26 21:02:16 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-26 21:02:07 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.021 |  |
| 2026-12-26 20:02:16 | Hanwella (Kelani Ganga) | 0.75 | 🟢 Normal | -0.021 |  |
| 2026-12-26 20:03:31 | Panadugama (Nilwala Ganga) | 4.19 | 🟢 Normal | -0.033 |  |
| 2026-12-26 20:05:37 | Baddegama (Gin Ganga) | 1.76 | 🟢 Normal | -0.041 |  |
| 2026-12-26 20:05:41 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.066 |  |
| 2026-12-26 21:00:55 | Siyambalanduwa (Heda Oya) | 1.53 | 🟢 Normal | -0.081 |  |
| 2026-12-26 21:01:09 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.111 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)