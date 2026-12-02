# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_02:20:45-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,036 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Dunamale — Alert; 🟡 Panadugama — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **26** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 02:20:45 | Peradeniya (Mahaweli Ganga) | 3.30 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-03 02:12:06 | Baddegama (Gin Ganga) | 2.60 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-03 02:06:57 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:06:43 | Dunamale (Aththanagalu Oya) | 3.50 | 🟡 Alert | 0.095 | 🔺 Rising |
| 2026-12-03 02:06:23 | Thalgahagoda (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 02:06:18 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | -0.148 |  |
| 2026-12-03 02:06:16 | Thaldena (Mahaweli Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:06:15 | Thaldena (Mahaweli Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:05:57 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:04:08 | Giriulla (Maha Oya) | 3.00 | 🟢 Normal | 0.503 | 🔺 Rising |
| 2026-12-03 02:04:01 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-03 02:03:29 | Rathnapura (Kalu Ganga) | 2.75 | 🟢 Normal | -0.049 |  |
| 2026-12-03 02:03:15 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-03 02:02:08 | Hanwella (Kelani Ganga) | 3.55 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-03 02:01:54 | Yaka Wewa (Ma Oya) | 3.10 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-03 02:01:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.022 |  |
| 2026-12-03 02:01:43 | Nawalapitiya (Mahaweli Ganga) | 1.30 | 🟢 Normal | -0.050 |  |
| 2026-12-03 02:01:41 | Glencourse (Kelani Ganga) | 11.81 | 🟢 Normal | -0.727 |  |
| 2026-12-03 02:01:40 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 02:01:36 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:01:31 | Ellagawa (Kalu Ganga) | 6.08 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-03 02:01:26 | Holombuwa (Kelani Ganga) | 1.16 | 🟢 Normal | -0.042 |  |
| 2026-12-03 02:01:15 | Moragaswewa (Deduru Oya) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:01:09 | Padiyathalawa (Maduru Oya) | 1.22 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 02:01:00 | Nakkala (Kumbukkan Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:00:20 | Wellawaya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 02:06:43 | Dunamale (Aththanagalu Oya) | 3.50 | 🟡 Alert | 0.095 | 🔺 Rising |
| 2026-12-03 01:23:11 | Panadugama (Nilwala Ganga) | 5.40 | 🟡 Alert | 0.015 | 🔺 Rising |
| 2026-12-03 01:41:00 | Magura (Kalu Ganga) | 4.37 | 🟡 Alert | -0.150 |  |
| 2026-12-03 01:04:25 | Urawa (Nilwala Ganga) | 1.68 | 🟢 Normal | 7.087 | 🔺 Rising |
| 2026-12-03 02:04:08 | Giriulla (Maha Oya) | 3.00 | 🟢 Normal | 0.503 | 🔺 Rising |
| 2026-12-03 02:04:01 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-03 02:01:31 | Ellagawa (Kalu Ganga) | 6.08 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-03 00:12:08 | Putupaula (Kalu Ganga) | 1.05 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-03 02:02:08 | Hanwella (Kelani Ganga) | 3.55 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-03 02:20:45 | Peradeniya (Mahaweli Ganga) | 3.30 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-03 02:01:54 | Yaka Wewa (Ma Oya) | 3.10 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-02 18:02:44 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-03 01:00:34 | Thawalama (Gin Ganga) | 2.73 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-03 00:03:04 | Manampitiya (Mahaweli Ganga) | 1.88 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-03 02:12:06 | Baddegama (Gin Ganga) | 2.60 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-03 02:01:09 | Padiyathalawa (Maduru Oya) | 1.22 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 01:01:01 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 00:00:17 | Horowpothana (Yan Oya) | 4.88 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-03 02:01:40 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 02:06:23 | Thalgahagoda (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 02:01:00 | Nakkala (Kumbukkan Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:01:15 | Moragaswewa (Deduru Oya) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:09:41 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:01:36 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:06:16 | Thaldena (Mahaweli Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:05:57 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:06:57 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-03 02:03:15 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-03 01:02:20 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.020 |  |
| 2026-12-03 02:00:20 | Wellawaya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.020 |  |
| 2026-12-03 02:01:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.022 |  |
| 2026-12-03 00:12:58 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | -0.028 |  |
| 2026-12-02 18:09:59 | Thanthirimale (Malwathu Oya) | 1.50 | 🟢 Normal | -0.035 |  |
| 2026-12-03 02:01:26 | Holombuwa (Kelani Ganga) | 1.16 | 🟢 Normal | -0.042 |  |
| 2026-12-03 02:03:29 | Rathnapura (Kalu Ganga) | 2.75 | 🟢 Normal | -0.049 |  |
| 2026-12-03 02:01:43 | Nawalapitiya (Mahaweli Ganga) | 1.30 | 🟢 Normal | -0.050 |  |
| 2026-12-03 02:06:18 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | -0.148 |  |
| 2026-12-03 02:01:41 | Glencourse (Kelani Ganga) | 11.81 | 🟢 Normal | -0.727 |  |
| 2026-12-03 00:07:31 | Pitabeddara (Nilwala Ganga) | 2.95 | 🟢 Normal | -54.000 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)