# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_22:23:46-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,065 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 22:23:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | -0.016 |  |
| 2026-12-10 22:16:26 | Magura (Kalu Ganga) | 1.75 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-10 22:11:55 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:10:01 | Dunamale (Aththanagalu Oya) | 1.66 | 🟢 Normal | -0.018 |  |
| 2026-12-10 22:10:00 | Thaldena (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.009 |  |
| 2026-12-10 22:09:48 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:09:40 | Horowpothana (Yan Oya) | 3.51 | 🟢 Normal | -0.124 |  |
| 2026-12-10 22:09:07 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:09:07 | Putupaula (Kalu Ganga) | 0.43 | 🟢 Normal | -0.126 |  |
| 2026-12-10 22:08:56 | Manampitiya (Mahaweli Ganga) | 4.59 | 🟠 Minor Flood | -0.222 |  |
| 2026-12-10 22:08:14 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 22:06:00 | Rathnapura (Kalu Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:05:48 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-10 22:05:46 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | -0.019 |  |
| 2026-12-10 22:05:45 | Hanwella (Kelani Ganga) | 1.94 | 🟢 Normal | -0.029 |  |
| 2026-12-10 22:05:44 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:05:27 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:05:16 | Badalgama (Maha Oya) | 3.56 | 🟢 Normal | -0.058 |  |
| 2026-12-10 22:04:08 | Giriulla (Maha Oya) | 2.42 | 🟢 Normal | -0.050 |  |
| 2026-12-10 22:03:34 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.050 |  |
| 2026-12-10 22:02:41 | Katharagama (Menik Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:02:29 | Thalgahagoda (Nilwala Ganga) | 1.14 | 🟢 Normal | -0.022 |  |
| 2026-12-10 22:02:22 | Moragaswewa (Deduru Oya) | 4.33 | 🟢 Normal | -0.023 |  |
| 2026-12-10 22:02:19 | Siyambalanduwa (Heda Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-10 22:02:09 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:01:48 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:01:48 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.061 |  |
| 2026-12-10 22:01:46 | Panadugama (Nilwala Ganga) | 3.81 | 🟢 Normal | -0.012 |  |
| 2026-12-10 22:01:25 | Glencourse (Kelani Ganga) | 10.09 | 🟢 Normal | -0.021 |  |
| 2026-12-10 22:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 22:01:14 | Ellagawa (Kalu Ganga) | 5.28 | 🟢 Normal | -0.021 |  |
| 2026-12-10 22:01:05 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:00:52 | Peradeniya (Mahaweli Ganga) | 3.06 | 🟢 Normal | -0.010 |  |
| 2026-12-10 22:00:47 | Nakkala (Kumbukkan Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:00:16 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 22:08:56 | Manampitiya (Mahaweli Ganga) | 4.59 | 🟠 Minor Flood | -0.222 |  |
| 2026-12-10 18:04:57 | Thanthirimale (Malwathu Oya) | 6.75 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-10 22:05:48 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-10 22:16:26 | Magura (Kalu Ganga) | 1.75 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-10 22:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 22:08:14 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 22:00:47 | Nakkala (Kumbukkan Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:01:48 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:05:27 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:02:09 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:09:07 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:01:05 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:02:41 | Katharagama (Menik Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:06:00 | Rathnapura (Kalu Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:11:55 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:05:44 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:09:48 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-10 22:10:00 | Thaldena (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.009 |  |
| 2026-12-10 22:00:52 | Peradeniya (Mahaweli Ganga) | 3.06 | 🟢 Normal | -0.010 |  |
| 2026-12-10 22:00:16 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-10 22:02:19 | Siyambalanduwa (Heda Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-10 22:01:46 | Panadugama (Nilwala Ganga) | 3.81 | 🟢 Normal | -0.012 |  |
| 2026-12-10 22:23:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | -0.016 |  |
| 2026-12-10 22:10:01 | Dunamale (Aththanagalu Oya) | 1.66 | 🟢 Normal | -0.018 |  |
| 2026-12-10 22:05:46 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | -0.019 |  |
| 2026-12-10 22:01:14 | Ellagawa (Kalu Ganga) | 5.28 | 🟢 Normal | -0.021 |  |
| 2026-12-10 22:01:25 | Glencourse (Kelani Ganga) | 10.09 | 🟢 Normal | -0.021 |  |
| 2026-12-10 22:02:29 | Thalgahagoda (Nilwala Ganga) | 1.14 | 🟢 Normal | -0.022 |  |
| 2026-12-10 22:02:22 | Moragaswewa (Deduru Oya) | 4.33 | 🟢 Normal | -0.023 |  |
| 2026-12-10 21:05:59 | Pitabeddara (Nilwala Ganga) | 1.19 | 🟢 Normal | -0.023 |  |
| 2026-12-10 22:05:45 | Hanwella (Kelani Ganga) | 1.94 | 🟢 Normal | -0.029 |  |
| 2026-12-10 22:03:34 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.050 |  |
| 2026-12-10 22:04:08 | Giriulla (Maha Oya) | 2.42 | 🟢 Normal | -0.050 |  |
| 2026-12-10 18:06:31 | Galgamuwa (Mee Oya) | 2.40 | 🟢 Normal | -0.057 |  |
| 2026-12-10 22:05:16 | Badalgama (Maha Oya) | 3.56 | 🟢 Normal | -0.058 |  |
| 2026-12-10 22:01:48 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.061 |  |
| 2026-12-10 22:09:40 | Horowpothana (Yan Oya) | 3.51 | 🟢 Normal | -0.124 |  |
| 2026-12-10 22:09:07 | Putupaula (Kalu Ganga) | 0.43 | 🟢 Normal | -0.126 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)