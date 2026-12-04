# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_11:03:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,261 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Panadugama — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **21** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 11:03:35 | Putupaula (Kalu Ganga) | 1.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 11:03:35 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | -0.057 |  |
| 2026-12-04 11:03:21 | Dunamale (Aththanagalu Oya) | 2.84 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:03:15 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | -0.043 |  |
| 2026-12-04 11:02:55 | Hanwella (Kelani Ganga) | 2.57 | 🟢 Normal | -0.070 |  |
| 2026-12-04 11:02:47 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | -0.029 |  |
| 2026-12-04 11:02:44 | Siyambalanduwa (Heda Oya) | 1.01 | 🟢 Normal | -0.019 |  |
| 2026-12-04 11:02:41 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | -0.011 |  |
| 2026-12-04 11:02:28 | Ellagawa (Kalu Ganga) | 5.70 | 🟢 Normal | -0.021 |  |
| 2026-12-04 11:02:19 | Weraganthota (Mahaweli Ganga) | -1.84 | 🟢 Normal | -0.099 |  |
| 2026-12-04 11:02:19 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:02:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.24 | 🟡 Alert | -0.020 |  |
| 2026-12-04 11:02:16 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:02:12 | Galgamuwa (Mee Oya) | 0.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 11:01:54 | Yaka Wewa (Ma Oya) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:01:21 | Moragaswewa (Deduru Oya) | 1.80 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-04 11:01:19 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:01:14 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-04 11:01:08 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:00:55 | Peradeniya (Mahaweli Ganga) | 2.23 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:00:25 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.050 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 10:09:39 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-04 11:02:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.24 | 🟡 Alert | -0.020 |  |
| 2026-12-04 10:04:53 | Panadugama (Nilwala Ganga) | 5.03 | 🟡 Alert | -0.021 |  |
| 2026-12-04 10:15:01 | Magura (Kalu Ganga) | 5.29 | 🟡 Alert | -0.075 |  |
| 2026-12-04 11:01:21 | Moragaswewa (Deduru Oya) | 1.80 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-04 11:03:35 | Putupaula (Kalu Ganga) | 1.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 10:06:30 | Baddegama (Gin Ganga) | 3.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 11:02:12 | Galgamuwa (Mee Oya) | 0.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 10:06:15 | Kithulgala (Kelani Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:04:17 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:06:04 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:04:40 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:02:19 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:02:16 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:01:08 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:01:19 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:01:18 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:14:12 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.009 |  |
| 2026-12-04 11:01:14 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-04 10:03:18 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | -0.010 |  |
| 2026-12-04 11:02:41 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | -0.011 |  |
| 2026-12-04 10:05:25 | Thaldena (Mahaweli Ganga) | 0.63 | 🟢 Normal | -0.019 |  |
| 2026-12-04 11:02:44 | Siyambalanduwa (Heda Oya) | 1.01 | 🟢 Normal | -0.019 |  |
| 2026-12-04 11:01:54 | Yaka Wewa (Ma Oya) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:03:21 | Dunamale (Aththanagalu Oya) | 2.84 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:00:55 | Peradeniya (Mahaweli Ganga) | 2.23 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:02:28 | Ellagawa (Kalu Ganga) | 5.70 | 🟢 Normal | -0.021 |  |
| 2026-12-04 11:02:47 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | -0.029 |  |
| 2026-12-04 10:06:53 | Badalgama (Maha Oya) | 3.18 | 🟢 Normal | -0.030 |  |
| 2026-12-04 10:05:21 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | -0.030 |  |
| 2026-12-04 10:00:39 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | -0.033 |  |
| 2026-12-04 10:15:17 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.042 |  |
| 2026-12-04 11:03:15 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | -0.043 |  |
| 2026-12-04 10:04:56 | Manampitiya (Mahaweli Ganga) | 2.25 | 🟢 Normal | -0.047 |  |
| 2026-12-04 11:00:25 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.050 |  |
| 2026-12-04 11:03:35 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | -0.057 |  |
| 2026-12-04 11:02:55 | Hanwella (Kelani Ganga) | 2.57 | 🟢 Normal | -0.070 |  |
| 2026-12-04 10:01:28 | Glencourse (Kelani Ganga) | 10.34 | 🟢 Normal | -0.096 |  |
| 2026-12-04 11:02:19 | Weraganthota (Mahaweli Ganga) | -1.84 | 🟢 Normal | -0.099 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)