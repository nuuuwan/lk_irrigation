# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_13:07:19-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,717 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Moragaswewa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **25** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 13:07:19 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-10 13:07:02 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:05:56 | Panadugama (Nilwala Ganga) | 3.96 | 🟢 Normal | -0.019 |  |
| 2026-12-10 13:05:40 | Galgamuwa (Mee Oya) | 2.63 | 🟢 Normal | -0.047 |  |
| 2026-12-10 13:05:22 | Thaldena (Mahaweli Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:05:20 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:04:45 | Pitabeddara (Nilwala Ganga) | 1.26 | 🟢 Normal | -0.019 |  |
| 2026-12-10 13:04:43 | Ellagawa (Kalu Ganga) | 5.56 | 🟢 Normal | -0.051 |  |
| 2026-12-10 13:04:43 | Dunamale (Aththanagalu Oya) | 2.04 | 🟢 Normal | -0.039 |  |
| 2026-12-10 13:04:27 | Holombuwa (Kelani Ganga) | 1.06 | 🟢 Normal | -0.040 |  |
| 2026-12-10 13:04:11 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:04:09 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |
| 2026-12-10 13:03:29 | Giriulla (Maha Oya) | 2.85 | 🟢 Normal | -0.049 |  |
| 2026-12-10 13:03:16 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-10 13:02:59 | Katharagama (Menik Ganga) | 1.86 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:02:48 | Hanwella (Kelani Ganga) | 2.18 | 🟢 Normal | -0.020 |  |
| 2026-12-10 13:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | -0.021 |  |
| 2026-12-10 13:02:00 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:01:58 | Nawalapitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:01:58 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | -0.060 |  |
| 2026-12-10 13:01:31 | Nakkala (Kumbukkan Oya) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-10 13:01:23 | Horowpothana (Yan Oya) | 5.50 | 🟢 Normal | -0.131 |  |
| 2026-12-10 13:01:18 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | -0.010 |  |
| 2026-12-10 13:00:08 | Siyambalanduwa (Heda Oya) | 1.56 | 🟢 Normal | -0.022 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 12:00:13 | Thanthirimale (Malwathu Oya) | 6.17 | 🟡 Alert | 0.071 | 🔺 Rising |
| 2026-12-10 12:01:59 | Moragaswewa (Deduru Oya) | 4.82 | 🟡 Alert | -0.278 |  |
| 2026-12-10 13:07:19 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-10 13:01:58 | Nawalapitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:02:00 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:07:02 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:05:20 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:02:16 | Baddegama (Gin Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:04:11 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:05:22 | Thaldena (Mahaweli Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:02:59 | Katharagama (Menik Ganga) | 1.86 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:05:59 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:21:04 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:02:59 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 13:04:09 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-10 12:11:56 | Thalgahagoda (Nilwala Ganga) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-10 13:01:18 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | -0.010 |  |
| 2026-12-10 13:05:56 | Panadugama (Nilwala Ganga) | 3.96 | 🟢 Normal | -0.019 |  |
| 2026-12-10 13:04:45 | Pitabeddara (Nilwala Ganga) | 1.26 | 🟢 Normal | -0.019 |  |
| 2026-12-10 13:02:48 | Hanwella (Kelani Ganga) | 2.18 | 🟢 Normal | -0.020 |  |
| 2026-12-10 13:03:16 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-10 13:01:31 | Nakkala (Kumbukkan Oya) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-10 12:03:55 | Badalgama (Maha Oya) | 3.94 | 🟢 Normal | -0.020 |  |
| 2026-12-10 13:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | -0.021 |  |
| 2026-12-10 13:00:08 | Siyambalanduwa (Heda Oya) | 1.56 | 🟢 Normal | -0.022 |  |
| 2026-12-10 12:01:50 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | -0.022 |  |
| 2026-12-10 12:04:56 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | -0.030 |  |
| 2026-12-10 12:03:50 | Rathnapura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.034 |  |
| 2026-12-10 13:04:43 | Dunamale (Aththanagalu Oya) | 2.04 | 🟢 Normal | -0.039 |  |
| 2026-12-10 13:04:27 | Holombuwa (Kelani Ganga) | 1.06 | 🟢 Normal | -0.040 |  |
| 2026-12-10 12:01:50 | Putupaula (Kalu Ganga) | 0.56 | 🟢 Normal | -0.041 |  |
| 2026-12-10 13:05:40 | Galgamuwa (Mee Oya) | 2.63 | 🟢 Normal | -0.047 |  |
| 2026-12-10 13:03:29 | Giriulla (Maha Oya) | 2.85 | 🟢 Normal | -0.049 |  |
| 2026-12-10 12:04:25 | Glencourse (Kelani Ganga) | 10.37 | 🟢 Normal | -0.050 |  |
| 2026-12-10 13:04:43 | Ellagawa (Kalu Ganga) | 5.56 | 🟢 Normal | -0.051 |  |
| 2026-12-10 13:01:58 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | -0.060 |  |
| 2026-12-10 13:01:23 | Horowpothana (Yan Oya) | 5.50 | 🟢 Normal | -0.131 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)