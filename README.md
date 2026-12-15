# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_23:03:33-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,576 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **16** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 23:03:33 | Badalgama (Maha Oya) | 3.33 | 🟢 Normal | -0.021 |  |
| 2026-12-15 23:03:30 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-15 23:03:18 | Hanwella (Kelani Ganga) | 2.94 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-15 23:02:33 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.000 |  |
| 2026-12-15 23:02:24 | Glencourse (Kelani Ganga) | 11.22 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-15 23:02:21 | Siyambalanduwa (Heda Oya) | 1.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 23:01:43 | Rathnapura (Kalu Ganga) | 2.76 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-15 23:01:42 | Moragaswewa (Deduru Oya) | 3.27 | 🟢 Normal | -0.040 |  |
| 2026-12-15 23:01:39 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-15 23:01:14 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 23:01:11 | Peradeniya (Mahaweli Ganga) | 3.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 23:01:10 | Nakkala (Kumbukkan Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-15 23:00:20 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:41:28 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:24:45 | Ellagawa (Kalu Ganga) | 7.50 | 🟢 Normal | -270.000 |  |
| 2026-12-15 22:24:43 | Ellagawa (Kalu Ganga) | 7.65 | 🟢 Normal | -270.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 22:05:33 | Manampitiya (Mahaweli Ganga) | 3.14 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-15 22:01:03 | Moraketiya (Walawe Ganga) | 3.05 | 🟡 Alert | -0.031 |  |
| 2026-12-15 22:03:53 | Deraniyagala (Kelani Ganga) | 1.47 | 🟢 Normal | 0.183 | 🔺 Rising |
| 2026-12-15 23:02:24 | Glencourse (Kelani Ganga) | 11.22 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-15 22:21:08 | Magura (Kalu Ganga) | 1.83 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-15 23:03:18 | Hanwella (Kelani Ganga) | 2.94 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-15 23:01:43 | Rathnapura (Kalu Ganga) | 2.76 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-15 22:18:12 | Dunamale (Aththanagalu Oya) | 2.35 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-15 22:02:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.37 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-15 22:05:05 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-15 22:05:55 | Putupaula (Kalu Ganga) | 1.25 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-15 23:01:11 | Peradeniya (Mahaweli Ganga) | 3.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 23:02:21 | Siyambalanduwa (Heda Oya) | 1.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 23:01:39 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:00:09 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-15 23:01:10 | Nakkala (Kumbukkan Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:02:31 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:04:53 | Horowpothana (Yan Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:04:12 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:02:35 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:01:11 | Padiyathalawa (Maduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-15 23:02:33 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:30 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:41:28 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 23:00:20 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 23:01:14 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 23:03:30 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-15 22:05:10 | Pitabeddara (Nilwala Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-15 22:03:30 | Thaldena (Mahaweli Ganga) | 0.88 | 🟢 Normal | -0.010 |  |
| 2026-12-15 21:02:30 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-15 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | -0.011 |  |
| 2026-12-15 22:05:34 | Baddegama (Gin Ganga) | 2.16 | 🟢 Normal | -0.020 |  |
| 2026-12-15 22:05:51 | Giriulla (Maha Oya) | 2.19 | 🟢 Normal | -0.021 |  |
| 2026-12-15 22:06:02 | Holombuwa (Kelani Ganga) | 0.96 | 🟢 Normal | -0.021 |  |
| 2026-12-15 23:03:33 | Badalgama (Maha Oya) | 3.33 | 🟢 Normal | -0.021 |  |
| 2026-12-15 23:01:42 | Moragaswewa (Deduru Oya) | 3.27 | 🟢 Normal | -0.040 |  |
| 2026-12-15 22:11:24 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.053 |  |
| 2026-12-15 22:04:49 | Panadugama (Nilwala Ganga) | 4.52 | 🟢 Normal | -0.071 |  |
| 2026-12-15 22:24:45 | Ellagawa (Kalu Ganga) | 7.50 | 🟢 Normal | -270.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)