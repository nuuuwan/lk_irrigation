# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_22:03:24-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,287 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Moragaswewa — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Galgamuwa — Alert; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 22:03:24 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | -0.047 |  |
| 2026-12-08 22:03:12 | Nawalapitiya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.010 |  |
| 2026-12-08 22:03:10 | Deraniyagala (Kelani Ganga) | 0.98 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-08 22:03:00 | Norwood (Kelani Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-08 22:02:54 | Dunamale (Aththanagalu Oya) | 2.42 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-08 22:02:40 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | -0.825 |  |
| 2026-12-08 22:02:38 | Nakkala (Kumbukkan Oya) | 4.06 | 🟢 Normal | -1.189 |  |
| 2026-12-08 22:02:29 | Katharagama (Menik Ganga) | 1.87 | 🟢 Normal | -0.011 |  |
| 2026-12-08 22:02:29 | Kithulgala (Kelani Ganga) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-08 22:02:21 | Kuda Oya (Kirindi Oya) | 2.13 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-08 22:02:10 | Siyambalanduwa (Heda Oya) | 2.97 | 🟢 Normal | -0.173 |  |
| 2026-12-08 22:02:05 | Moraketiya (Walawe Ganga) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-08 22:01:53 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.012 |  |
| 2026-12-08 22:01:48 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-08 22:01:35 | Thanamalwila (Kirindi Oya) | 1.95 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-08 22:01:33 | Thaldena (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.498 |  |
| 2026-12-08 22:01:25 | Peradeniya (Mahaweli Ganga) | 5.13 | 🟡 Alert | -0.021 |  |
| 2026-12-08 22:00:36 | Manampitiya (Mahaweli Ganga) | 5.43 | 🟠 Minor Flood | 0.011 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 21:01:51 | Moragaswewa (Deduru Oya) | 6.69 | 🟠 Minor Flood | 0.161 | 🔺 Rising |
| 2026-12-08 22:00:36 | Manampitiya (Mahaweli Ganga) | 5.43 | 🟠 Minor Flood | 0.011 | 🔺 Rising |
| 2026-12-08 21:04:35 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 18:05:25 | Galgamuwa (Mee Oya) | 4.87 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-08 21:06:05 | Horowpothana (Yan Oya) | 7.16 | 🟡 Alert | 0.011 | 🔺 Rising |
| 2026-12-08 22:01:25 | Peradeniya (Mahaweli Ganga) | 5.13 | 🟡 Alert | -0.021 |  |
| 2026-12-08 18:06:57 | Weraganthota (Mahaweli Ganga) | 4.49 | 🟢 Normal | 1.015 | 🔺 Rising |
| 2026-12-08 21:04:26 | Giriulla (Maha Oya) | 3.35 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-08 21:01:31 | Glencourse (Kelani Ganga) | 10.76 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-08 22:02:54 | Dunamale (Aththanagalu Oya) | 2.42 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-08 21:08:35 | Badalgama (Maha Oya) | 3.92 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-08 18:00:11 | Thanthirimale (Malwathu Oya) | 4.11 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-08 21:00:34 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-08 22:03:10 | Deraniyagala (Kelani Ganga) | 0.98 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-08 21:01:50 | Rathnapura (Kalu Ganga) | 1.95 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-08 22:02:21 | Kuda Oya (Kirindi Oya) | 2.13 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-08 20:04:39 | Magura (Kalu Ganga) | 1.77 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-08 21:07:53 | Hanwella (Kelani Ganga) | 2.34 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 22:01:35 | Thanamalwila (Kirindi Oya) | 1.95 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-08 21:02:19 | Ellagawa (Kalu Ganga) | 5.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 22:02:29 | Kithulgala (Kelani Ganga) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-08 21:07:53 | Pitabeddara (Nilwala Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-08 22:02:05 | Moraketiya (Walawe Ganga) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-08 21:10:26 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | 0.000 |  |
| 2026-12-08 22:01:48 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-08 22:03:12 | Nawalapitiya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.010 |  |
| 2026-12-08 22:03:00 | Norwood (Kelani Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-08 22:02:29 | Katharagama (Menik Ganga) | 1.87 | 🟢 Normal | -0.011 |  |
| 2026-12-08 22:01:53 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.012 |  |
| 2026-12-08 21:06:06 | Panadugama (Nilwala Ganga) | 4.98 | 🟢 Normal | -0.028 |  |
| 2026-12-08 21:01:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.034 |  |
| 2026-12-08 21:10:15 | Holombuwa (Kelani Ganga) | 2.26 | 🟢 Normal | -0.039 |  |
| 2026-12-08 22:03:24 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | -0.047 |  |
| 2026-12-08 21:01:08 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.048 |  |
| 2026-12-08 22:02:10 | Siyambalanduwa (Heda Oya) | 2.97 | 🟢 Normal | -0.173 |  |
| 2026-12-08 21:03:28 | Padiyathalawa (Maduru Oya) | 3.25 | 🟢 Normal | -0.429 |  |
| 2026-12-08 22:01:33 | Thaldena (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.498 |  |
| 2026-12-08 22:02:40 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | -0.825 |  |
| 2026-12-08 22:02:38 | Nakkala (Kumbukkan Oya) | 4.06 | 🟢 Normal | -1.189 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)