# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_19:06:01-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,944 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **27** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 19:06:01 | Badalgama (Maha Oya) | 3.70 | 🟢 Normal | -0.028 |  |
| 2026-12-10 19:05:42 | Nagalagam Street (Kelani Ganga) | 0.32 | 🟢 Normal | -0.108 |  |
| 2026-12-10 19:05:38 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 19:05:18 | Hanwella (Kelani Ganga) | 2.02 | 🟢 Normal | -0.029 |  |
| 2026-12-10 19:05:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.019 |  |
| 2026-12-10 19:04:36 | Thalgahagoda (Nilwala Ganga) | 1.20 | 🟢 Normal | -0.037 |  |
| 2026-12-10 19:04:35 | Panadugama (Nilwala Ganga) | 3.84 | 🟢 Normal | -0.019 |  |
| 2026-12-10 19:04:35 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-10 19:04:05 | Horowpothana (Yan Oya) | 3.95 | 🟢 Normal | -0.149 |  |
| 2026-12-10 19:03:47 | Dunamale (Aththanagalu Oya) | 1.74 | 🟢 Normal | -0.209 |  |
| 2026-12-10 19:03:43 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-10 19:03:26 | Giriulla (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 19:03:13 | Deraniyagala (Kelani Ganga) | 0.68 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-10 19:03:09 | Siyambalanduwa (Heda Oya) | 1.40 | 🟢 Normal | -0.029 |  |
| 2026-12-10 19:03:03 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.040 |  |
| 2026-12-10 19:02:21 | Moragaswewa (Deduru Oya) | 4.40 | 🟢 Normal | -0.020 |  |
| 2026-12-10 19:02:11 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | -0.030 |  |
| 2026-12-10 19:02:08 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 19:02:06 | Nakkala (Kumbukkan Oya) | 1.92 | 🟢 Normal | -0.030 |  |
| 2026-12-10 19:02:04 | Magura (Kalu Ganga) | 1.65 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-10 19:01:52 | Ellagawa (Kalu Ganga) | 5.35 | 🟢 Normal | -0.030 |  |
| 2026-12-10 19:00:43 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 19:00:29 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-10 19:00:15 | Peradeniya (Mahaweli Ganga) | 3.08 | 🟢 Normal | -0.022 |  |
| 2026-12-10 19:00:12 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:46:35 | Dunamale (Aththanagalu Oya) | 1.80 | 🟢 Normal | -0.209 |  |
| 2026-12-10 18:32:29 | Thalgahagoda (Nilwala Ganga) | 1.22 | 🟢 Normal | -0.037 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 18:06:06 | Manampitiya (Mahaweli Ganga) | 5.03 | 🟠 Minor Flood | -0.086 |  |
| 2026-12-10 18:04:57 | Thanthirimale (Malwathu Oya) | 6.75 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-10 19:02:04 | Magura (Kalu Ganga) | 1.65 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-10 19:03:13 | Deraniyagala (Kelani Ganga) | 0.68 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-10 19:03:43 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-10 19:00:12 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-10 19:00:29 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-10 19:02:08 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 19:03:26 | Giriulla (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:03:18 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:01:44 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:06:42 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-10 19:00:43 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:02:02 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:01:32 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 19:05:38 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 19:04:35 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-10 18:04:57 | Katharagama (Menik Ganga) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-10 18:05:13 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-10 19:05:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.019 |  |
| 2026-12-10 19:04:35 | Panadugama (Nilwala Ganga) | 3.84 | 🟢 Normal | -0.019 |  |
| 2026-12-10 19:02:21 | Moragaswewa (Deduru Oya) | 4.40 | 🟢 Normal | -0.020 |  |
| 2026-12-10 19:00:15 | Peradeniya (Mahaweli Ganga) | 3.08 | 🟢 Normal | -0.022 |  |
| 2026-12-10 18:04:11 | Pitabeddara (Nilwala Ganga) | 1.23 | 🟢 Normal | -0.023 |  |
| 2026-12-10 18:02:13 | Rathnapura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.024 |  |
| 2026-12-10 19:06:01 | Badalgama (Maha Oya) | 3.70 | 🟢 Normal | -0.028 |  |
| 2026-12-10 19:03:09 | Siyambalanduwa (Heda Oya) | 1.40 | 🟢 Normal | -0.029 |  |
| 2026-12-10 19:05:18 | Hanwella (Kelani Ganga) | 2.02 | 🟢 Normal | -0.029 |  |
| 2026-12-10 19:02:11 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | -0.030 |  |
| 2026-12-10 19:01:52 | Ellagawa (Kalu Ganga) | 5.35 | 🟢 Normal | -0.030 |  |
| 2026-12-10 19:02:06 | Nakkala (Kumbukkan Oya) | 1.92 | 🟢 Normal | -0.030 |  |
| 2026-12-10 19:04:36 | Thalgahagoda (Nilwala Ganga) | 1.20 | 🟢 Normal | -0.037 |  |
| 2026-12-10 19:03:03 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.040 |  |
| 2026-12-10 18:06:31 | Galgamuwa (Mee Oya) | 2.40 | 🟢 Normal | -0.057 |  |
| 2026-12-10 18:00:56 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | -0.072 |  |
| 2026-12-10 19:05:42 | Nagalagam Street (Kelani Ganga) | 0.32 | 🟢 Normal | -0.108 |  |
| 2026-12-10 19:04:05 | Horowpothana (Yan Oya) | 3.95 | 🟢 Normal | -0.149 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |
| 2026-12-10 19:03:47 | Dunamale (Aththanagalu Oya) | 1.74 | 🟢 Normal | -0.209 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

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

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)