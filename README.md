# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_16:03:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,054 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Moragaswewa — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Padiyathalawa — Alert; 🟡 Peradeniya — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **12** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 16:03:25 | Weraganthota (Mahaweli Ganga) | 2.49 | 🟢 Normal | 0.716 | 🔺 Rising |
| 2026-12-08 16:03:20 | Katharagama (Menik Ganga) | 1.55 | 🟢 Normal | 0.262 | 🔺 Rising |
| 2026-12-08 16:02:40 | Nawalapitiya (Mahaweli Ganga) | 1.61 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-08 16:02:12 | Thalgahagoda (Nilwala Ganga) | 1.73 | 🟠 Minor Flood | -0.022 |  |
| 2026-12-08 16:02:10 | Horowpothana (Yan Oya) | 7.09 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-08 16:01:54 | Nakkala (Kumbukkan Oya) | 2.88 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-08 16:01:46 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.091 |  |
| 2026-12-08 16:01:16 | Peradeniya (Mahaweli Ganga) | 5.10 | 🟡 Alert | 0.824 | 🔺 Rising |
| 2026-12-08 16:01:12 | Moragaswewa (Deduru Oya) | 6.10 | 🟠 Minor Flood | 0.125 | 🔺 Rising |
| 2026-12-08 16:00:58 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 16:00:46 | Thanthirimale (Malwathu Oya) | 3.99 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-08 16:00:07 | Siyambalanduwa (Heda Oya) | 2.63 | 🟢 Normal | 0.361 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 16:01:12 | Moragaswewa (Deduru Oya) | 6.10 | 🟠 Minor Flood | 0.125 | 🔺 Rising |
| 2026-12-08 15:06:35 | Manampitiya (Mahaweli Ganga) | 5.25 | 🟠 Minor Flood | 0.067 | 🔺 Rising |
| 2026-12-08 16:02:12 | Thalgahagoda (Nilwala Ganga) | 1.73 | 🟠 Minor Flood | -0.022 |  |
| 2026-12-08 15:03:19 | Padiyathalawa (Maduru Oya) | 4.22 | 🟡 Alert | 1.313 | 🔺 Rising |
| 2026-12-08 16:01:16 | Peradeniya (Mahaweli Ganga) | 5.10 | 🟡 Alert | 0.824 | 🔺 Rising |
| 2026-12-08 16:02:10 | Horowpothana (Yan Oya) | 7.09 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-08 15:02:07 | Panadugama (Nilwala Ganga) | 5.09 | 🟡 Alert | -0.022 |  |
| 2026-12-08 16:03:25 | Weraganthota (Mahaweli Ganga) | 2.49 | 🟢 Normal | 0.716 | 🔺 Rising |
| 2026-12-08 16:00:07 | Siyambalanduwa (Heda Oya) | 2.63 | 🟢 Normal | 0.361 | 🔺 Rising |
| 2026-12-08 16:03:20 | Katharagama (Menik Ganga) | 1.55 | 🟢 Normal | 0.262 | 🔺 Rising |
| 2026-12-08 16:02:40 | Nawalapitiya (Mahaweli Ganga) | 1.61 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-08 15:05:30 | Galgamuwa (Mee Oya) | 4.77 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-08 16:01:54 | Nakkala (Kumbukkan Oya) | 2.88 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-08 16:00:46 | Thanthirimale (Malwathu Oya) | 3.99 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-08 15:03:33 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-08 15:04:41 | Thaldena (Mahaweli Ganga) | 1.68 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-08 15:03:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-08 15:05:14 | Rathnapura (Kalu Ganga) | 1.84 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-08 15:03:34 | Wellawaya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 15:05:22 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 15:09:27 | Urawa (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 15:06:12 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 15:07:51 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 15:05:02 | Kuda Oya (Kirindi Oya) | 1.77 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 15:08:15 | Ellagawa (Kalu Ganga) | 5.39 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-08 15:05:24 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-08 15:11:27 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-08 15:03:45 | Giriulla (Maha Oya) | 2.80 | 🟢 Normal | 0.000 |  |
| 2026-12-08 15:06:07 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | 0.000 |  |
| 2026-12-08 16:00:58 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 15:04:16 | Deraniyagala (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-08 15:10:47 | Baddegama (Gin Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-08 14:09:51 | Moraketiya (Walawe Ganga) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-08 15:06:57 | Dunamale (Aththanagalu Oya) | 1.97 | 🟢 Normal | 0.000 |  |
| 2026-12-08 15:06:33 | Badalgama (Maha Oya) | 3.80 | 🟢 Normal | 0.000 |  |
| 2026-12-08 15:06:56 | Holombuwa (Kelani Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-08 15:06:46 | Hanwella (Kelani Ganga) | 2.49 | 🟢 Normal | -0.047 |  |
| 2026-12-08 15:05:43 | Glencourse (Kelani Ganga) | 10.46 | 🟢 Normal | -0.052 |  |
| 2026-12-08 16:01:46 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.091 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)