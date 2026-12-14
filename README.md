# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_13:34:50-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,325 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **27** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 13:34:50 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:32:51 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-14 13:15:37 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:14:48 | Panadugama (Nilwala Ganga) | 3.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 13:09:53 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:09:20 | Glencourse (Kelani Ganga) | 9.99 | 🟢 Normal | -0.009 |  |
| 2026-12-14 13:07:45 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:07:32 | Rathnapura (Kalu Ganga) | 1.72 | 🟢 Normal | -0.029 |  |
| 2026-12-14 13:07:03 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-14 13:06:25 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.085 |  |
| 2026-12-14 13:06:11 | Badalgama (Maha Oya) | 3.35 | 🟢 Normal | -0.019 |  |
| 2026-12-14 13:06:07 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:05:47 | Thanthirimale (Malwathu Oya) | 2.54 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:05:45 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | -0.020 |  |
| 2026-12-14 13:05:24 | Moragaswewa (Deduru Oya) | 4.10 | 🟢 Normal | -0.030 |  |
| 2026-12-14 13:05:13 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:05:00 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | -0.053 |  |
| 2026-12-14 13:04:48 | Giriulla (Maha Oya) | 2.13 | 🟢 Normal | -0.029 |  |
| 2026-12-14 13:04:41 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | -0.010 |  |
| 2026-12-14 13:04:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.11 | 🟢 Normal | -0.126 |  |
| 2026-12-14 13:04:41 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-14 13:04:26 | Ellagawa (Kalu Ganga) | 5.45 | 🟢 Normal | -0.050 |  |
| 2026-12-14 13:04:17 | Putupaula (Kalu Ganga) | 0.69 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 13:04:13 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-14 13:04:06 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-14 13:03:48 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:03:46 | Siyambalanduwa (Heda Oya) | 1.13 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 13:00:58 | Manampitiya (Mahaweli Ganga) | 3.56 | 🟡 Alert | -0.011 |  |
| 2026-12-14 13:01:35 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | 0.283 | 🔺 Rising |
| 2026-12-14 13:32:51 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-14 13:04:17 | Putupaula (Kalu Ganga) | 0.69 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 13:04:41 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-14 13:14:48 | Panadugama (Nilwala Ganga) | 3.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 13:07:03 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-14 13:09:53 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:01:45 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:15:37 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:05:13 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:02:44 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:07:45 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:02:22 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:01:12 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:06:07 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:05:47 | Thanthirimale (Malwathu Oya) | 2.54 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:34:50 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:02:10 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 13:09:20 | Glencourse (Kelani Ganga) | 9.99 | 🟢 Normal | -0.009 |  |
| 2026-12-14 13:02:30 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-14 13:04:06 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-14 13:04:41 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | -0.010 |  |
| 2026-12-14 13:04:13 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-14 13:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-14 13:03:46 | Siyambalanduwa (Heda Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-14 13:02:38 | Wellawaya (Kirindi Oya) | 0.90 | 🟢 Normal | -0.010 |  |
| 2026-12-14 13:02:50 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.011 |  |
| 2026-12-14 13:06:11 | Badalgama (Maha Oya) | 3.35 | 🟢 Normal | -0.019 |  |
| 2026-12-14 13:05:45 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | -0.020 |  |
| 2026-12-14 13:07:32 | Rathnapura (Kalu Ganga) | 1.72 | 🟢 Normal | -0.029 |  |
| 2026-12-14 13:04:48 | Giriulla (Maha Oya) | 2.13 | 🟢 Normal | -0.029 |  |
| 2026-12-14 13:05:24 | Moragaswewa (Deduru Oya) | 4.10 | 🟢 Normal | -0.030 |  |
| 2026-12-14 13:04:26 | Ellagawa (Kalu Ganga) | 5.45 | 🟢 Normal | -0.050 |  |
| 2026-12-14 13:02:49 | Hanwella (Kelani Ganga) | 1.93 | 🟢 Normal | -0.050 |  |
| 2026-12-14 13:05:00 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | -0.053 |  |
| 2026-12-14 13:06:25 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.085 |  |
| 2026-12-14 13:04:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.11 | 🟢 Normal | -0.126 |  |
| 2026-12-14 13:01:28 | Weraganthota (Mahaweli Ganga) | -0.12 | 🟢 Normal | -0.218 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)