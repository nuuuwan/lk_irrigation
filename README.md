# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_16:05:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,832 measurements** from **39** stations.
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
| 2026-12-10 16:05:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.30 | 🟢 Normal | -0.019 |  |
| 2026-12-10 16:05:08 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | -0.052 |  |
| 2026-12-10 16:05:07 | Putupaula (Kalu Ganga) | 0.84 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-10 16:04:32 | Dunamale (Aththanagalu Oya) | 1.92 | 🟢 Normal | -0.078 |  |
| 2026-12-10 16:04:25 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-10 16:04:08 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:03:48 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.048 |  |
| 2026-12-10 16:03:33 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.329 | 🔺 Rising |
| 2026-12-10 16:03:11 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-10 16:03:09 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:03:00 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | -0.047 |  |
| 2026-12-10 16:02:43 | Thaldena (Mahaweli Ganga) | 1.29 | 🟢 Normal | -0.029 |  |
| 2026-12-10 16:02:41 | Hanwella (Kelani Ganga) | 2.10 | 🟢 Normal | -0.030 |  |
| 2026-12-10 16:02:31 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:02:31 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-10 16:02:10 | Katharagama (Menik Ganga) | 1.59 | 🟢 Normal | -0.183 |  |
| 2026-12-10 16:02:09 | Panadugama (Nilwala Ganga) | 3.90 | 🟢 Normal | -0.021 |  |
| 2026-12-10 16:01:54 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | -0.011 |  |
| 2026-12-10 16:01:42 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:01:39 | Glencourse (Kelani Ganga) | 10.23 | 🟢 Normal | -0.010 |  |
| 2026-12-10 16:01:21 | Giriulla (Maha Oya) | 2.70 | 🟢 Normal | -0.080 |  |
| 2026-12-10 16:01:12 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-10 16:01:12 | Moragaswewa (Deduru Oya) | 4.46 | 🟢 Normal | -0.041 |  |
| 2026-12-10 16:01:00 | Horowpothana (Yan Oya) | 4.50 | 🟢 Normal | -0.200 |  |
| 2026-12-10 16:00:41 | Nakkala (Kumbukkan Oya) | 1.98 | 🟢 Normal | -0.032 |  |
| 2026-12-10 16:00:15 | Pitabeddara (Nilwala Ganga) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-10 16:00:08 | Siyambalanduwa (Heda Oya) | 1.49 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 15:03:53 | Thanthirimale (Malwathu Oya) | 6.51 | 🟡 Alert | 0.061 | 🔺 Rising |
| 2026-12-10 16:03:33 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.329 | 🔺 Rising |
| 2026-12-10 16:05:07 | Putupaula (Kalu Ganga) | 0.84 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-10 15:08:35 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-10 16:04:25 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-10 16:01:12 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-10 16:03:09 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:02:22 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:01:42 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:02:31 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-10 15:19:41 | Thalgahagoda (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:04:08 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 16:03:11 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-10 16:02:31 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-10 16:01:39 | Glencourse (Kelani Ganga) | 10.23 | 🟢 Normal | -0.010 |  |
| 2026-12-10 16:00:15 | Pitabeddara (Nilwala Ganga) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-10 16:01:54 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | -0.011 |  |
| 2026-12-10 15:03:50 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | -0.011 |  |
| 2026-12-10 15:09:19 | Rathnapura (Kalu Ganga) | 1.75 | 🟢 Normal | -0.018 |  |
| 2026-12-10 16:05:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.30 | 🟢 Normal | -0.019 |  |
| 2026-12-10 16:02:09 | Panadugama (Nilwala Ganga) | 3.90 | 🟢 Normal | -0.021 |  |
| 2026-12-10 16:00:08 | Siyambalanduwa (Heda Oya) | 1.49 | 🟢 Normal | -0.021 |  |
| 2026-12-10 15:08:03 | Badalgama (Maha Oya) | 3.84 | 🟢 Normal | -0.029 |  |
| 2026-12-10 16:02:43 | Thaldena (Mahaweli Ganga) | 1.29 | 🟢 Normal | -0.029 |  |
| 2026-12-10 16:02:41 | Hanwella (Kelani Ganga) | 2.10 | 🟢 Normal | -0.030 |  |
| 2026-12-10 16:00:41 | Nakkala (Kumbukkan Oya) | 1.98 | 🟢 Normal | -0.032 |  |
| 2026-12-10 15:01:11 | Peradeniya (Mahaweli Ganga) | 3.20 | 🟢 Normal | -0.037 |  |
| 2026-12-10 15:05:29 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | -0.040 |  |
| 2026-12-10 16:01:12 | Moragaswewa (Deduru Oya) | 4.46 | 🟢 Normal | -0.041 |  |
| 2026-12-10 16:03:00 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | -0.047 |  |
| 2026-12-10 16:03:48 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.048 |  |
| 2026-12-10 15:07:08 | Galgamuwa (Mee Oya) | 2.55 | 🟢 Normal | -0.048 |  |
| 2026-12-10 16:05:08 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | -0.052 |  |
| 2026-12-10 16:04:32 | Dunamale (Aththanagalu Oya) | 1.92 | 🟢 Normal | -0.078 |  |
| 2026-12-10 16:01:21 | Giriulla (Maha Oya) | 2.70 | 🟢 Normal | -0.080 |  |
| 2026-12-10 16:02:10 | Katharagama (Menik Ganga) | 1.59 | 🟢 Normal | -0.183 |  |
| 2026-12-10 16:01:00 | Horowpothana (Yan Oya) | 4.50 | 🟢 Normal | -0.200 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)