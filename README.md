# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_08:27:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,050 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 08:27:37 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | -0.008 |  |
| 2026-12-05 08:13:27 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | -0.011 |  |
| 2026-12-05 08:13:02 | Rathnapura (Kalu Ganga) | 1.73 | 🟢 Normal | -0.058 |  |
| 2026-12-05 08:09:00 | Magura (Kalu Ganga) | 3.80 | 🟢 Normal | -0.079 |  |
| 2026-12-05 08:07:46 | Peradeniya (Mahaweli Ganga) | 2.34 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-05 08:07:35 | Badalgama (Maha Oya) | 2.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 08:07:03 | Manampitiya (Mahaweli Ganga) | 2.14 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-05 08:06:39 | Thanthirimale (Malwathu Oya) | 1.83 | 🟢 Normal | -0.009 |  |
| 2026-12-05 08:06:38 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:06:34 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:06:31 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:05:56 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-05 08:05:52 | Baddegama (Gin Ganga) | 2.81 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:05:51 | Panadugama (Nilwala Ganga) | 4.91 | 🟢 Normal | -0.076 |  |
| 2026-12-05 08:05:46 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-05 08:05:40 | Weraganthota (Mahaweli Ganga) | -1.02 | 🟢 Normal | -0.085 |  |
| 2026-12-05 08:05:34 | Thanamalwila (Kirindi Oya) | 1.20 | 🟢 Normal | -0.048 |  |
| 2026-12-05 08:05:21 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | -0.049 |  |
| 2026-12-05 08:05:10 | Wellawaya (Kirindi Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:05:09 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:04:40 | Moragaswewa (Deduru Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:04:24 | Moragaswewa (Deduru Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:04:22 | Hanwella (Kelani Ganga) | 1.92 | 🟢 Normal | -0.020 |  |
| 2026-12-05 08:04:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.08 | 🟡 Alert | 0.029 | 🔺 Rising |
| 2026-12-05 08:04:01 | Moragaswewa (Deduru Oya) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:04:00 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | -0.020 |  |
| 2026-12-05 08:03:55 | Ellagawa (Kalu Ganga) | 5.58 | 🟢 Normal | -0.030 |  |
| 2026-12-05 08:03:44 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-05 08:03:36 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | -0.238 |  |
| 2026-12-05 08:03:34 | Pitabeddara (Nilwala Ganga) | 1.54 | 🟢 Normal | -0.033 |  |
| 2026-12-05 08:03:16 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.029 |  |
| 2026-12-05 08:03:10 | Giriulla (Maha Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-05 08:02:48 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:02:17 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:02:10 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:01:51 | Nakkala (Kumbukkan Oya) | 1.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 08:01:39 | Thawalama (Gin Ganga) | 2.62 | 🟢 Normal | -0.262 |  |
| 2026-12-05 08:01:36 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | -0.061 |  |
| 2026-12-05 08:01:15 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:00:59 | Horowpothana (Yan Oya) | 3.25 | 🟢 Normal | -0.095 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 08:04:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.08 | 🟡 Alert | 0.029 | 🔺 Rising |
| 2026-12-05 08:05:56 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-05 08:07:46 | Peradeniya (Mahaweli Ganga) | 2.34 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-05 08:07:03 | Manampitiya (Mahaweli Ganga) | 2.14 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-05 08:05:46 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-05 08:01:51 | Nakkala (Kumbukkan Oya) | 1.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 08:07:35 | Badalgama (Maha Oya) | 2.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 08:05:10 | Wellawaya (Kirindi Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:04:40 | Moragaswewa (Deduru Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:01:15 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:02:10 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 07:07:40 | Galgamuwa (Mee Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:02:48 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:05:52 | Baddegama (Gin Ganga) | 2.81 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:02:17 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:06:31 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:05:09 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:06:34 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:06:38 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-05 08:27:37 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | -0.008 |  |
| 2026-12-05 08:06:39 | Thanthirimale (Malwathu Oya) | 1.83 | 🟢 Normal | -0.009 |  |
| 2026-12-05 08:03:10 | Giriulla (Maha Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-05 08:03:44 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-05 08:13:27 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | -0.011 |  |
| 2026-12-05 08:04:22 | Hanwella (Kelani Ganga) | 1.92 | 🟢 Normal | -0.020 |  |
| 2026-12-05 08:04:00 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | -0.020 |  |
| 2026-12-05 08:03:16 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.029 |  |
| 2026-12-05 08:03:55 | Ellagawa (Kalu Ganga) | 5.58 | 🟢 Normal | -0.030 |  |
| 2026-12-05 08:03:34 | Pitabeddara (Nilwala Ganga) | 1.54 | 🟢 Normal | -0.033 |  |
| 2026-12-05 08:05:34 | Thanamalwila (Kirindi Oya) | 1.20 | 🟢 Normal | -0.048 |  |
| 2026-12-05 08:05:21 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | -0.049 |  |
| 2026-12-05 08:13:02 | Rathnapura (Kalu Ganga) | 1.73 | 🟢 Normal | -0.058 |  |
| 2026-12-05 08:01:36 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | -0.061 |  |
| 2026-12-05 08:05:51 | Panadugama (Nilwala Ganga) | 4.91 | 🟢 Normal | -0.076 |  |
| 2026-12-05 08:09:00 | Magura (Kalu Ganga) | 3.80 | 🟢 Normal | -0.079 |  |
| 2026-12-05 08:05:40 | Weraganthota (Mahaweli Ganga) | -1.02 | 🟢 Normal | -0.085 |  |
| 2026-12-05 08:00:59 | Horowpothana (Yan Oya) | 3.25 | 🟢 Normal | -0.095 |  |
| 2026-12-05 08:03:36 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | -0.238 |  |
| 2026-12-05 08:01:39 | Thawalama (Gin Ganga) | 2.62 | 🟢 Normal | -0.262 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)