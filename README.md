# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_11:18:09-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,346 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 11:18:09 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | -0.074 |  |
| 2026-12-13 11:16:13 | Rathnapura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.083 |  |
| 2026-12-13 11:12:54 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:11:57 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:11:47 | Panadugama (Nilwala Ganga) | 3.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:11:40 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:11:16 | Weraganthota (Mahaweli Ganga) | -0.23 | 🟢 Normal | 0.670 | 🔺 Rising |
| 2026-12-13 11:11:07 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | -0.019 |  |
| 2026-12-13 11:10:24 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | -0.019 |  |
| 2026-12-13 11:09:55 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:06:16 | Glencourse (Kelani Ganga) | 10.12 | 🟢 Normal | -0.086 |  |
| 2026-12-13 11:06:03 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:05:58 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:05:57 | Thalgahagoda (Nilwala Ganga) | 0.79 | 🟢 Normal | -0.029 |  |
| 2026-12-13 11:05:57 | Manampitiya (Mahaweli Ganga) | 4.91 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-13 11:05:43 | Putupaula (Kalu Ganga) | 0.69 | 🟢 Normal | -0.061 |  |
| 2026-12-13 11:04:41 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.015 |  |
| 2026-12-13 11:04:02 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | -0.013 |  |
| 2026-12-13 11:03:11 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 11:03:10 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:03:04 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | -0.052 |  |
| 2026-12-13 11:02:58 | Hanwella (Kelani Ganga) | 2.36 | 🟢 Normal | -0.072 |  |
| 2026-12-13 11:02:40 | Siyambalanduwa (Heda Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-13 11:02:26 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-13 11:02:15 | Katharagama (Menik Ganga) | -0.01 | 🟢 Normal | -0.021 |  |
| 2026-12-13 11:02:10 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-13 11:02:09 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | -0.050 |  |
| 2026-12-13 11:01:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.49 | 🟢 Normal | -0.021 |  |
| 2026-12-13 11:01:47 | Thaldena (Mahaweli Ganga) | 1.06 | 🟢 Normal | -0.036 |  |
| 2026-12-13 11:01:44 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:01:31 | Peradeniya (Mahaweli Ganga) | 3.43 | 🟢 Normal | -0.020 |  |
| 2026-12-13 11:01:25 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | -0.010 |  |
| 2026-12-13 11:01:16 | Thanthirimale (Malwathu Oya) | 2.95 | 🟢 Normal | -0.119 |  |
| 2026-12-13 11:01:15 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:01:06 | Nakkala (Kumbukkan Oya) | 1.72 | 🟢 Normal | -0.020 |  |
| 2026-12-13 11:01:06 | Ellagawa (Kalu Ganga) | 5.75 | 🟢 Normal | -0.060 |  |
| 2026-12-13 11:01:06 | Moragaswewa (Deduru Oya) | 3.21 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-13 11:01:04 | Giriulla (Maha Oya) | 1.81 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 11:05:57 | Manampitiya (Mahaweli Ganga) | 4.91 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-13 11:11:16 | Weraganthota (Mahaweli Ganga) | -0.23 | 🟢 Normal | 0.670 | 🔺 Rising |
| 2026-12-13 11:02:26 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-13 11:01:06 | Moragaswewa (Deduru Oya) | 3.21 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-13 11:03:11 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 11:12:54 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:01:44 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:01:04 | Giriulla (Maha Oya) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:11:40 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-13 10:05:34 | Galgamuwa (Mee Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:06:03 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:03:10 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:11:47 | Panadugama (Nilwala Ganga) | 3.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:05:58 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:09:55 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:11:57 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:01:15 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-13 11:02:40 | Siyambalanduwa (Heda Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-13 11:01:25 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | -0.010 |  |
| 2026-12-13 11:02:10 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-13 11:04:02 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | -0.013 |  |
| 2026-12-13 11:04:41 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.015 |  |
| 2026-12-13 11:10:24 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | -0.019 |  |
| 2026-12-13 11:11:07 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | -0.019 |  |
| 2026-12-13 11:01:06 | Nakkala (Kumbukkan Oya) | 1.72 | 🟢 Normal | -0.020 |  |
| 2026-12-13 11:01:31 | Peradeniya (Mahaweli Ganga) | 3.43 | 🟢 Normal | -0.020 |  |
| 2026-12-13 11:01:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.49 | 🟢 Normal | -0.021 |  |
| 2026-12-13 11:02:15 | Katharagama (Menik Ganga) | -0.01 | 🟢 Normal | -0.021 |  |
| 2026-12-13 11:05:57 | Thalgahagoda (Nilwala Ganga) | 0.79 | 🟢 Normal | -0.029 |  |
| 2026-12-13 11:01:47 | Thaldena (Mahaweli Ganga) | 1.06 | 🟢 Normal | -0.036 |  |
| 2026-12-13 11:02:09 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | -0.050 |  |
| 2026-12-13 11:03:04 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | -0.052 |  |
| 2026-12-13 11:01:06 | Ellagawa (Kalu Ganga) | 5.75 | 🟢 Normal | -0.060 |  |
| 2026-12-13 11:05:43 | Putupaula (Kalu Ganga) | 0.69 | 🟢 Normal | -0.061 |  |
| 2026-12-13 11:02:58 | Hanwella (Kelani Ganga) | 2.36 | 🟢 Normal | -0.072 |  |
| 2026-12-13 11:18:09 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | -0.074 |  |
| 2026-12-13 11:16:13 | Rathnapura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.083 |  |
| 2026-12-13 11:06:16 | Glencourse (Kelani Ganga) | 10.12 | 🟢 Normal | -0.086 |  |
| 2026-12-13 11:01:16 | Thanthirimale (Malwathu Oya) | 2.95 | 🟢 Normal | -0.119 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)