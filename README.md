# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_08:09:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,532 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Moragaswewa — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Horowpothana — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **32** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 08:09:07 | Holombuwa (Kelani Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:08:38 | Panadugama (Nilwala Ganga) | 4.07 | 🟢 Normal | -0.030 |  |
| 2026-12-10 08:08:07 | Rathnapura (Kalu Ganga) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:08:05 | Rathnapura (Kalu Ganga) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:07:57 | Dunamale (Aththanagalu Oya) | 2.14 | 🟢 Normal | -0.037 |  |
| 2026-12-10 08:07:07 | Thawalama (Gin Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:07:03 | Pitabeddara (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:06:41 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-10 08:06:40 | Siyambalanduwa (Heda Oya) | 1.71 | 🟢 Normal | -0.048 |  |
| 2026-12-10 08:06:34 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | -0.053 |  |
| 2026-12-10 08:06:30 | Badalgama (Maha Oya) | 4.02 | 🟢 Normal | -0.040 |  |
| 2026-12-10 08:06:19 | Thaldena (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.053 |  |
| 2026-12-10 08:05:06 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.092 |  |
| 2026-12-10 08:04:22 | Glencourse (Kelani Ganga) | 10.44 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:04:18 | Thanamalwila (Kirindi Oya) | 1.49 | 🟢 Normal | -0.049 |  |
| 2026-12-10 08:03:43 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:03:26 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | -0.021 |  |
| 2026-12-10 08:03:25 | Magura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-10 08:03:13 | Hanwella (Kelani Ganga) | 2.31 | 🟢 Normal | -0.031 |  |
| 2026-12-10 08:03:07 | Katharagama (Menik Ganga) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:02:55 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-10 08:02:16 | Ellagawa (Kalu Ganga) | 5.79 | 🟢 Normal | -0.030 |  |
| 2026-12-10 08:02:12 | Horowpothana (Yan Oya) | 7.07 | 🟡 Alert | -0.042 |  |
| 2026-12-10 08:02:08 | Nakkala (Kumbukkan Oya) | 2.21 | 🟢 Normal | -0.030 |  |
| 2026-12-10 08:02:08 | Baddegama (Gin Ganga) | 1.37 | 🟢 Normal | -0.034 |  |
| 2026-12-10 08:01:56 | Nawalapitiya (Mahaweli Ganga) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-10 08:01:48 | Giriulla (Maha Oya) | 3.08 | 🟢 Normal | -0.020 |  |
| 2026-12-10 08:01:44 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | -0.046 |  |
| 2026-12-10 08:01:43 | Moraketiya (Walawe Ganga) | 1.82 | 🟢 Normal | -0.080 |  |
| 2026-12-10 08:01:42 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-10 08:01:31 | Kuda Oya (Kirindi Oya) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:00:48 | Thanthirimale (Malwathu Oya) | 5.81 | 🟡 Alert | 0.035 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 06:03:19 | Moragaswewa (Deduru Oya) | 6.45 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-10 08:00:48 | Thanthirimale (Malwathu Oya) | 5.81 | 🟡 Alert | 0.035 | 🔺 Rising |
| 2026-12-10 08:02:12 | Horowpothana (Yan Oya) | 7.07 | 🟡 Alert | -0.042 |  |
| 2026-12-10 06:07:59 | Thalgahagoda (Nilwala Ganga) | 1.44 | 🟡 Alert | -0.088 |  |
| 2026-12-10 07:02:11 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-10 08:06:41 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-10 08:07:03 | Pitabeddara (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:03:43 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:04:22 | Glencourse (Kelani Ganga) | 10.44 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:03:07 | Katharagama (Menik Ganga) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:09:07 | Holombuwa (Kelani Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:08:07 | Rathnapura (Kalu Ganga) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:07:07 | Thawalama (Gin Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-10 07:07:33 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:01:31 | Kuda Oya (Kirindi Oya) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-10 08:03:25 | Magura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-10 08:02:55 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-10 08:01:56 | Nawalapitiya (Mahaweli Ganga) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-10 08:01:42 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-10 08:01:48 | Giriulla (Maha Oya) | 3.08 | 🟢 Normal | -0.020 |  |
| 2026-12-10 08:03:26 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | -0.021 |  |
| 2026-12-10 08:02:08 | Nakkala (Kumbukkan Oya) | 2.21 | 🟢 Normal | -0.030 |  |
| 2026-12-10 08:02:16 | Ellagawa (Kalu Ganga) | 5.79 | 🟢 Normal | -0.030 |  |
| 2026-12-10 08:08:38 | Panadugama (Nilwala Ganga) | 4.07 | 🟢 Normal | -0.030 |  |
| 2026-12-10 08:03:13 | Hanwella (Kelani Ganga) | 2.31 | 🟢 Normal | -0.031 |  |
| 2026-12-10 08:02:08 | Baddegama (Gin Ganga) | 1.37 | 🟢 Normal | -0.034 |  |
| 2026-12-10 08:07:57 | Dunamale (Aththanagalu Oya) | 2.14 | 🟢 Normal | -0.037 |  |
| 2026-12-10 08:06:30 | Badalgama (Maha Oya) | 4.02 | 🟢 Normal | -0.040 |  |
| 2026-12-10 08:01:44 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | -0.046 |  |
| 2026-12-10 08:06:40 | Siyambalanduwa (Heda Oya) | 1.71 | 🟢 Normal | -0.048 |  |
| 2026-12-10 08:04:18 | Thanamalwila (Kirindi Oya) | 1.49 | 🟢 Normal | -0.049 |  |
| 2026-12-10 08:06:19 | Thaldena (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.053 |  |
| 2026-12-10 08:06:34 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | -0.053 |  |
| 2026-12-10 07:09:29 | Galgamuwa (Mee Oya) | 3.18 | 🟢 Normal | -0.068 |  |
| 2026-12-10 08:01:43 | Moraketiya (Walawe Ganga) | 1.82 | 🟢 Normal | -0.080 |  |
| 2026-12-10 08:05:06 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.092 |  |
| 2026-12-10 07:06:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.65 | 🟢 Normal | -0.120 |  |
| 2026-12-09 18:01:31 | Weraganthota (Mahaweli Ganga) | 3.95 | 🟢 Normal | -0.278 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)