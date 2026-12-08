# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_21:03:28-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,249 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Moragaswewa — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Thaldena — Alert; 🟡 Galgamuwa — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **17** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 21:03:28 | Padiyathalawa (Maduru Oya) | 3.25 | 🟢 Normal | -0.429 |  |
| 2026-12-08 21:03:27 | Peradeniya (Mahaweli Ganga) | 5.15 | 🟡 Alert | 0.000 |  |
| 2026-12-08 21:03:16 | Siyambalanduwa (Heda Oya) | 3.14 | 🟢 Normal | -0.061 |  |
| 2026-12-08 21:02:56 | Kuda Oya (Kirindi Oya) | 2.10 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-08 21:02:55 | Dunamale (Aththanagalu Oya) | 2.34 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-08 21:02:19 | Ellagawa (Kalu Ganga) | 5.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 21:02:16 | Yaka Wewa (Ma Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-08 21:01:51 | Moragaswewa (Deduru Oya) | 6.69 | 🟠 Minor Flood | 0.161 | 🔺 Rising |
| 2026-12-08 21:01:50 | Rathnapura (Kalu Ganga) | 1.95 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-08 21:01:35 | Wellawaya (Kirindi Oya) | 1.84 | 🟢 Normal | -0.059 |  |
| 2026-12-08 21:01:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.034 |  |
| 2026-12-08 21:01:31 | Glencourse (Kelani Ganga) | 10.76 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-08 21:01:23 | Moraketiya (Walawe Ganga) | 2.15 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-08 21:01:08 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.048 |  |
| 2026-12-08 21:01:04 | Nakkala (Kumbukkan Oya) | 5.28 | 🟡 Alert | -0.208 |  |
| 2026-12-08 21:00:34 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-08 20:25:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.92 | 🟢 Normal | -0.034 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 21:01:51 | Moragaswewa (Deduru Oya) | 6.69 | 🟠 Minor Flood | 0.161 | 🔺 Rising |
| 2026-12-08 20:16:51 | Manampitiya (Mahaweli Ganga) | 5.40 | 🟠 Minor Flood | 0.017 | 🔺 Rising |
| 2026-12-08 20:04:58 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 20:04:52 | Thaldena (Mahaweli Ganga) | 3.10 | 🟡 Alert | 0.662 | 🔺 Rising |
| 2026-12-08 18:05:25 | Galgamuwa (Mee Oya) | 4.87 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-08 20:09:34 | Horowpothana (Yan Oya) | 7.15 | 🟡 Alert | 0.000 |  |
| 2026-12-08 21:03:27 | Peradeniya (Mahaweli Ganga) | 5.15 | 🟡 Alert | 0.000 |  |
| 2026-12-08 20:02:11 | Panadugama (Nilwala Ganga) | 5.01 | 🟡 Alert | -0.023 |  |
| 2026-12-08 21:01:04 | Nakkala (Kumbukkan Oya) | 5.28 | 🟡 Alert | -0.208 |  |
| 2026-12-08 18:06:57 | Weraganthota (Mahaweli Ganga) | 4.49 | 🟢 Normal | 1.015 | 🔺 Rising |
| 2026-12-08 20:08:00 | Holombuwa (Kelani Ganga) | 2.30 | 🟢 Normal | 0.180 | 🔺 Rising |
| 2026-12-08 20:06:21 | Giriulla (Maha Oya) | 3.24 | 🟢 Normal | 0.151 | 🔺 Rising |
| 2026-12-08 21:01:31 | Glencourse (Kelani Ganga) | 10.76 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-08 21:02:55 | Dunamale (Aththanagalu Oya) | 2.34 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-08 18:00:11 | Thanthirimale (Malwathu Oya) | 4.11 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-08 20:12:28 | Katharagama (Menik Ganga) | 2.00 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-08 21:00:34 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-08 20:04:05 | Deraniyagala (Kelani Ganga) | 0.94 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-08 21:01:50 | Rathnapura (Kalu Ganga) | 1.95 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-08 20:10:25 | Badalgama (Maha Oya) | 3.85 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-08 21:02:56 | Kuda Oya (Kirindi Oya) | 2.10 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-08 21:01:23 | Moraketiya (Walawe Ganga) | 2.15 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-08 20:03:55 | Nawalapitiya (Mahaweli Ganga) | 1.87 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-08 20:04:39 | Magura (Kalu Ganga) | 1.77 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-08 21:02:19 | Ellagawa (Kalu Ganga) | 5.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 20:03:46 | Kithulgala (Kelani Ganga) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-08 21:02:16 | Yaka Wewa (Ma Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-08 20:06:03 | Pitabeddara (Nilwala Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-08 20:06:53 | Urawa (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-08 20:02:50 | Thanamalwila (Kirindi Oya) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-08 20:07:00 | Norwood (Kelani Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-08 20:06:06 | Hanwella (Kelani Ganga) | 2.32 | 🟢 Normal | -0.019 |  |
| 2026-12-08 20:00:10 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | -0.022 |  |
| 2026-12-08 20:01:28 | Baddegama (Gin Ganga) | 1.82 | 🟢 Normal | -0.022 |  |
| 2026-12-08 21:01:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.034 |  |
| 2026-12-08 21:01:08 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.048 |  |
| 2026-12-08 21:01:35 | Wellawaya (Kirindi Oya) | 1.84 | 🟢 Normal | -0.059 |  |
| 2026-12-08 21:03:16 | Siyambalanduwa (Heda Oya) | 3.14 | 🟢 Normal | -0.061 |  |
| 2026-12-08 21:03:28 | Padiyathalawa (Maduru Oya) | 3.25 | 🟢 Normal | -0.429 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)