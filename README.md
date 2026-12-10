# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_01:03:21-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,147 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **15** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 01:03:21 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-11 01:03:15 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-11 01:02:41 | Moragaswewa (Deduru Oya) | 4.27 | 🟢 Normal | -0.039 |  |
| 2026-12-11 01:02:31 | Norwood (Kelani Ganga) | 0.88 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-11 01:02:13 | Siyambalanduwa (Heda Oya) | 1.30 | 🟢 Normal | -0.021 |  |
| 2026-12-11 01:02:05 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 01:01:19 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-11 01:01:13 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-11 01:01:13 | Ellagawa (Kalu Ganga) | 5.21 | 🟢 Normal | -0.021 |  |
| 2026-12-11 01:01:11 | Peradeniya (Mahaweli Ganga) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-11 01:01:09 | Rathnapura (Kalu Ganga) | 1.64 | 🟢 Normal | -0.013 |  |
| 2026-12-11 01:01:08 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 01:00:43 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | 0.000 |  |
| 2026-12-11 00:32:26 | Dunamale (Aththanagalu Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-11 00:28:02 | Horowpothana (Yan Oya) | 3.32 | 🟢 Normal | -0.082 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 00:00:33 | Manampitiya (Mahaweli Ganga) | 4.39 | 🟠 Minor Flood | -0.101 |  |
| 2026-12-10 18:04:57 | Thanthirimale (Malwathu Oya) | 6.75 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-11 00:09:45 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.164 | 🔺 Rising |
| 2026-12-11 01:03:15 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-11 00:02:45 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-11 00:02:17 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-11 01:02:31 | Norwood (Kelani Ganga) | 0.88 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-11 00:12:03 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 01:01:19 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-11 01:02:05 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 00:17:43 | Nakkala (Kumbukkan Oya) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 00:01:49 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 01:03:21 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-11 01:01:08 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 01:00:43 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | 0.000 |  |
| 2026-12-11 00:32:26 | Dunamale (Aththanagalu Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-11 00:03:36 | Katharagama (Menik Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-11 00:01:47 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-11 01:01:11 | Peradeniya (Mahaweli Ganga) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-11 01:01:13 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-11 00:04:41 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-11 00:13:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-11 00:02:34 | Panadugama (Nilwala Ganga) | 3.79 | 🟢 Normal | -0.010 |  |
| 2026-12-11 00:03:47 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-11 00:07:59 | Baddegama (Gin Ganga) | 1.29 | 🟢 Normal | -0.012 |  |
| 2026-12-11 01:01:09 | Rathnapura (Kalu Ganga) | 1.64 | 🟢 Normal | -0.013 |  |
| 2026-12-11 00:02:28 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.018 |  |
| 2026-12-11 00:08:38 | Hanwella (Kelani Ganga) | 1.90 | 🟢 Normal | -0.019 |  |
| 2026-12-11 00:03:11 | Thaldena (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.019 |  |
| 2026-12-10 23:01:18 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.020 |  |
| 2026-12-11 01:02:13 | Siyambalanduwa (Heda Oya) | 1.30 | 🟢 Normal | -0.021 |  |
| 2026-12-11 00:02:54 | Thawalama (Gin Ganga) | 1.66 | 🟢 Normal | -0.021 |  |
| 2026-12-11 00:02:21 | Badalgama (Maha Oya) | 3.50 | 🟢 Normal | -0.021 |  |
| 2026-12-11 01:01:13 | Ellagawa (Kalu Ganga) | 5.21 | 🟢 Normal | -0.021 |  |
| 2026-12-11 00:03:36 | Giriulla (Maha Oya) | 2.35 | 🟢 Normal | -0.031 |  |
| 2026-12-11 01:02:41 | Moragaswewa (Deduru Oya) | 4.27 | 🟢 Normal | -0.039 |  |
| 2026-12-10 18:06:31 | Galgamuwa (Mee Oya) | 2.40 | 🟢 Normal | -0.057 |  |
| 2026-12-11 00:28:02 | Horowpothana (Yan Oya) | 3.32 | 🟢 Normal | -0.082 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)