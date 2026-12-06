# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_09:03:26-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,974 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **20** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 09:03:26 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:03:24 | Nagalagam Street (Kelani Ganga) | 0.47 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-06 09:03:20 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.021 |  |
| 2026-12-06 09:03:16 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:56 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:50 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:41 | Hanwella (Kelani Ganga) | 1.70 | 🟢 Normal | -0.020 |  |
| 2026-12-06 09:02:40 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:38 | Dunamale (Aththanagalu Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:30 | Moragaswewa (Deduru Oya) | 4.40 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 09:01:58 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | -0.051 |  |
| 2026-12-06 09:01:42 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-06 09:01:21 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:01:20 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:01:12 | Putupaula (Kalu Ganga) | 0.81 | 🟢 Normal | -0.033 |  |
| 2026-12-06 09:01:06 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:00:59 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | -0.042 |  |
| 2026-12-06 09:00:58 | Manampitiya (Mahaweli Ganga) | 4.22 | 🟡 Alert | 0.042 | 🔺 Rising |
| 2026-12-06 09:00:45 | Thanthirimale (Malwathu Oya) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 08:25:06 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 09:00:58 | Manampitiya (Mahaweli Ganga) | 4.22 | 🟡 Alert | 0.042 | 🔺 Rising |
| 2026-12-06 08:25:06 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 08:03:20 | Horowpothana (Yan Oya) | 4.75 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-06 09:03:24 | Nagalagam Street (Kelani Ganga) | 0.47 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-06 08:11:54 | Galgamuwa (Mee Oya) | 0.70 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-06 09:02:30 | Moragaswewa (Deduru Oya) | 4.40 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 09:03:26 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:01:06 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:01:20 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 08:02:22 | Giriulla (Maha Oya) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-06 08:10:33 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:40 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:03:16 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:38 | Dunamale (Aththanagalu Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:56 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:02:50 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | 0.000 |  |
| 2026-12-06 08:06:16 | Rathnapura (Kalu Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:00:45 | Thanthirimale (Malwathu Oya) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 09:01:21 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-06 08:14:06 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | -0.009 |  |
| 2026-12-06 09:01:42 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-06 08:04:44 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-06 08:03:34 | Glencourse (Kelani Ganga) | 9.87 | 🟢 Normal | -0.011 |  |
| 2026-12-06 08:03:40 | Magura (Kalu Ganga) | 2.16 | 🟢 Normal | -0.016 |  |
| 2026-12-06 08:14:17 | Urawa (Nilwala Ganga) | 0.93 | 🟢 Normal | -0.019 |  |
| 2026-12-06 09:02:41 | Hanwella (Kelani Ganga) | 1.70 | 🟢 Normal | -0.020 |  |
| 2026-12-06 09:03:20 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.021 |  |
| 2026-12-06 08:01:47 | Ellagawa (Kalu Ganga) | 5.06 | 🟢 Normal | -0.021 |  |
| 2026-12-06 08:01:52 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | -0.030 |  |
| 2026-12-06 09:01:12 | Putupaula (Kalu Ganga) | 0.81 | 🟢 Normal | -0.033 |  |
| 2026-12-06 08:12:05 | Peradeniya (Mahaweli Ganga) | 2.72 | 🟢 Normal | -0.034 |  |
| 2026-12-06 09:00:59 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | -0.042 |  |
| 2026-12-06 09:01:58 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | -0.051 |  |
| 2026-12-06 08:03:06 | Panadugama (Nilwala Ganga) | 4.78 | 🟢 Normal | -0.053 |  |
| 2026-12-06 08:03:30 | Baddegama (Gin Ganga) | 2.40 | 🟢 Normal | -0.065 |  |
| 2026-12-06 08:02:31 | Weraganthota (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.081 |  |
| 2026-12-06 08:02:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.85 | 🟢 Normal | -0.092 |  |
| 2026-12-06 08:06:25 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.235 |  |
| 2026-12-06 08:12:48 | Padiyathalawa (Maduru Oya) | 2.10 | 🟢 Normal | -0.386 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)