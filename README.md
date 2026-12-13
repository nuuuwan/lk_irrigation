# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_09:08:29-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,268 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 09:08:29 | Glencourse (Kelani Ganga) | 10.28 | 🟢 Normal | -0.078 |  |
| 2026-12-13 09:07:19 | Galgamuwa (Mee Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:06:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.55 | 🟢 Normal | -0.070 |  |
| 2026-12-13 09:06:11 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.060 |  |
| 2026-12-13 09:06:06 | Thaldena (Mahaweli Ganga) | 1.11 | 🟢 Normal | -0.019 |  |
| 2026-12-13 09:05:54 | Magura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.087 |  |
| 2026-12-13 09:05:51 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:05:27 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | -0.023 |  |
| 2026-12-13 09:05:13 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:05:10 | Katharagama (Menik Ganga) | 0.02 | 🟢 Normal | -0.012 |  |
| 2026-12-13 09:04:15 | Siyambalanduwa (Heda Oya) | 1.37 | 🟢 Normal | -0.048 |  |
| 2026-12-13 09:04:11 | Panadugama (Nilwala Ganga) | 3.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 09:04:10 | Putupaula (Kalu Ganga) | 0.87 | 🟢 Normal | -0.104 |  |
| 2026-12-13 09:03:48 | Moragaswewa (Deduru Oya) | 3.12 | 🟢 Normal | 0.151 | 🔺 Rising |
| 2026-12-13 09:03:29 | Kithulgala (Kelani Ganga) | 1.35 | 🟢 Normal | -0.477 |  |
| 2026-12-13 09:03:14 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.049 |  |
| 2026-12-13 09:02:54 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | -0.011 |  |
| 2026-12-13 09:02:33 | Hanwella (Kelani Ganga) | 2.51 | 🟢 Normal | -0.071 |  |
| 2026-12-13 09:02:32 | Nakkala (Kumbukkan Oya) | 1.76 | 🟢 Normal | -0.020 |  |
| 2026-12-13 09:02:32 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | -0.051 |  |
| 2026-12-13 09:02:25 | Giriulla (Maha Oya) | 1.80 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 09:02:20 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | -0.041 |  |
| 2026-12-13 09:02:19 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:02:09 | Badalgama (Maha Oya) | 2.98 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-13 09:02:09 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:02:05 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-13 09:01:57 | Padiyathalawa (Maduru Oya) | 1.55 | 🟢 Normal | -0.054 |  |
| 2026-12-13 09:01:54 | Peradeniya (Mahaweli Ganga) | 3.49 | 🟢 Normal | -0.011 |  |
| 2026-12-13 09:01:51 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:01:41 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:01:40 | Manampitiya (Mahaweli Ganga) | 4.86 | 🟠 Minor Flood | 0.072 | 🔺 Rising |
| 2026-12-13 09:01:39 | Ellagawa (Kalu Ganga) | 5.86 | 🟢 Normal | -0.021 |  |
| 2026-12-13 09:01:38 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:01:16 | Thalgahagoda (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:01:11 | Weraganthota (Mahaweli Ganga) | 0.38 | 🟢 Normal | -0.176 |  |
| 2026-12-13 09:01:05 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:00:48 | Thanthirimale (Malwathu Oya) | 3.05 | 🟢 Normal | -0.051 |  |
| 2026-12-13 09:00:29 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | -0.020 |  |
| 2026-12-13 08:35:56 | Moragaswewa (Deduru Oya) | 3.05 | 🟢 Normal | 0.151 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 09:01:40 | Manampitiya (Mahaweli Ganga) | 4.86 | 🟠 Minor Flood | 0.072 | 🔺 Rising |
| 2026-12-13 09:03:48 | Moragaswewa (Deduru Oya) | 3.12 | 🟢 Normal | 0.151 | 🔺 Rising |
| 2026-12-13 09:02:05 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-13 09:02:09 | Badalgama (Maha Oya) | 2.98 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-13 09:04:11 | Panadugama (Nilwala Ganga) | 3.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 09:02:25 | Giriulla (Maha Oya) | 1.80 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 09:01:05 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:01:51 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:07:19 | Galgamuwa (Mee Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:01:41 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:07:31 | Baddegama (Gin Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:05:13 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:01:38 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:05:51 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:01:16 | Thalgahagoda (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:02:19 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:02:09 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-13 09:01:54 | Peradeniya (Mahaweli Ganga) | 3.49 | 🟢 Normal | -0.011 |  |
| 2026-12-13 09:02:54 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | -0.011 |  |
| 2026-12-13 09:05:10 | Katharagama (Menik Ganga) | 0.02 | 🟢 Normal | -0.012 |  |
| 2026-12-13 09:06:06 | Thaldena (Mahaweli Ganga) | 1.11 | 🟢 Normal | -0.019 |  |
| 2026-12-13 09:00:29 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | -0.020 |  |
| 2026-12-13 09:02:32 | Nakkala (Kumbukkan Oya) | 1.76 | 🟢 Normal | -0.020 |  |
| 2026-12-13 09:01:39 | Ellagawa (Kalu Ganga) | 5.86 | 🟢 Normal | -0.021 |  |
| 2026-12-13 09:05:27 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | -0.023 |  |
| 2026-12-13 09:02:20 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | -0.041 |  |
| 2026-12-13 09:04:15 | Siyambalanduwa (Heda Oya) | 1.37 | 🟢 Normal | -0.048 |  |
| 2026-12-13 09:03:14 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.049 |  |
| 2026-12-13 09:02:32 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | -0.051 |  |
| 2026-12-13 09:00:48 | Thanthirimale (Malwathu Oya) | 3.05 | 🟢 Normal | -0.051 |  |
| 2026-12-13 09:01:57 | Padiyathalawa (Maduru Oya) | 1.55 | 🟢 Normal | -0.054 |  |
| 2026-12-13 09:06:11 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.060 |  |
| 2026-12-13 09:06:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.55 | 🟢 Normal | -0.070 |  |
| 2026-12-13 09:02:33 | Hanwella (Kelani Ganga) | 2.51 | 🟢 Normal | -0.071 |  |
| 2026-12-13 09:08:29 | Glencourse (Kelani Ganga) | 10.28 | 🟢 Normal | -0.078 |  |
| 2026-12-13 09:05:54 | Magura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.087 |  |
| 2026-12-13 09:04:10 | Putupaula (Kalu Ganga) | 0.87 | 🟢 Normal | -0.104 |  |
| 2026-12-13 09:01:11 | Weraganthota (Mahaweli Ganga) | 0.38 | 🟢 Normal | -0.176 |  |
| 2026-12-13 09:03:29 | Kithulgala (Kelani Ganga) | 1.35 | 🟢 Normal | -0.477 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)