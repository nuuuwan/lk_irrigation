# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_21:05:26-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,149 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Moragaswewa — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Horowpothana — Alert; 🟡 Thalgahagoda — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 21:05:26 | Ellagawa (Kalu Ganga) | 5.60 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-09 21:05:24 | Rathnapura (Kalu Ganga) | 2.93 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-09 21:04:55 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-09 21:04:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.40 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-09 21:04:51 | Hanwella (Kelani Ganga) | 2.55 | 🟢 Normal | -0.038 |  |
| 2026-12-09 21:04:39 | Katharagama (Menik Ganga) | 2.01 | 🟢 Normal | -0.030 |  |
| 2026-12-09 21:04:15 | Moraketiya (Walawe Ganga) | 2.69 | 🟢 Normal | 0.000 |  |
| 2026-12-09 21:04:10 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.029 |  |
| 2026-12-09 21:03:45 | Nawalapitiya (Mahaweli Ganga) | 1.51 | 🟢 Normal | -0.009 |  |
| 2026-12-09 21:03:02 | Thaldena (Mahaweli Ganga) | 1.72 | 🟢 Normal | -0.069 |  |
| 2026-12-09 21:02:39 | Giriulla (Maha Oya) | 3.60 | 🟢 Normal | -0.040 |  |
| 2026-12-09 21:02:19 | Deraniyagala (Kelani Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-09 21:02:17 | Nakkala (Kumbukkan Oya) | 2.80 | 🟢 Normal | -0.100 |  |
| 2026-12-09 21:02:06 | Peradeniya (Mahaweli Ganga) | 3.88 | 🟢 Normal | -0.020 |  |
| 2026-12-09 21:02:06 | Siyambalanduwa (Heda Oya) | 2.53 | 🟢 Normal | -0.124 |  |
| 2026-12-09 21:01:37 | Glencourse (Kelani Ganga) | 10.60 | 🟢 Normal | -0.050 |  |
| 2026-12-09 21:01:31 | Horowpothana (Yan Oya) | 7.48 | 🟡 Alert | 0.000 |  |
| 2026-12-09 21:01:29 | Kuda Oya (Kirindi Oya) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-09 21:01:27 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 21:01:25 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | -0.030 |  |
| 2026-12-09 21:01:08 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | -0.046 |  |
| 2026-12-09 20:44:30 | Horowpothana (Yan Oya) | 7.48 | 🟡 Alert | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 20:10:33 | Moragaswewa (Deduru Oya) | 6.91 | 🟠 Minor Flood | -0.052 |  |
| 2026-12-09 18:01:23 | Thanthirimale (Malwathu Oya) | 5.26 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-09 21:01:31 | Horowpothana (Yan Oya) | 7.48 | 🟡 Alert | 0.000 |  |
| 2026-12-09 20:19:35 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-09 18:02:25 | Galgamuwa (Mee Oya) | 5.18 | 🟡 Alert | -0.118 |  |
| 2026-12-09 21:05:24 | Rathnapura (Kalu Ganga) | 2.93 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-09 21:04:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.40 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-09 21:05:26 | Ellagawa (Kalu Ganga) | 5.60 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-09 21:01:27 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:00:51 | Magura (Kalu Ganga) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 21:04:55 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:06:08 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-09 21:04:15 | Moraketiya (Walawe Ganga) | 2.69 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:31:14 | Dunamale (Aththanagalu Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-09 21:01:29 | Kuda Oya (Kirindi Oya) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-09 20:02:03 | Thanamalwila (Kirindi Oya) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-09 21:03:45 | Nawalapitiya (Mahaweli Ganga) | 1.51 | 🟢 Normal | -0.009 |  |
| 2026-12-09 21:02:19 | Deraniyagala (Kelani Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-09 20:11:25 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | -0.017 |  |
| 2026-12-09 20:08:12 | Thawalama (Gin Ganga) | 1.85 | 🟢 Normal | -0.019 |  |
| 2026-12-09 20:33:51 | Panadugama (Nilwala Ganga) | 4.32 | 🟢 Normal | -0.019 |  |
| 2026-12-09 21:02:06 | Peradeniya (Mahaweli Ganga) | 3.88 | 🟢 Normal | -0.020 |  |
| 2026-12-09 20:06:33 | Badalgama (Maha Oya) | 4.38 | 🟢 Normal | -0.022 |  |
| 2026-12-09 20:05:26 | Pitabeddara (Nilwala Ganga) | 1.34 | 🟢 Normal | -0.022 |  |
| 2026-12-09 21:04:10 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.029 |  |
| 2026-12-09 21:04:39 | Katharagama (Menik Ganga) | 2.01 | 🟢 Normal | -0.030 |  |
| 2026-12-09 21:01:25 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | -0.030 |  |
| 2026-12-09 21:04:51 | Hanwella (Kelani Ganga) | 2.55 | 🟢 Normal | -0.038 |  |
| 2026-12-09 20:07:02 | Baddegama (Gin Ganga) | 1.46 | 🟢 Normal | -0.040 |  |
| 2026-12-09 21:02:39 | Giriulla (Maha Oya) | 3.60 | 🟢 Normal | -0.040 |  |
| 2026-12-09 20:03:27 | Holombuwa (Kelani Ganga) | 1.42 | 🟢 Normal | -0.041 |  |
| 2026-12-09 21:01:08 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | -0.046 |  |
| 2026-12-09 21:01:37 | Glencourse (Kelani Ganga) | 10.60 | 🟢 Normal | -0.050 |  |
| 2026-12-09 21:03:02 | Thaldena (Mahaweli Ganga) | 1.72 | 🟢 Normal | -0.069 |  |
| 2026-12-09 21:02:17 | Nakkala (Kumbukkan Oya) | 2.80 | 🟢 Normal | -0.100 |  |
| 2026-12-09 20:02:28 | Padiyathalawa (Maduru Oya) | 2.40 | 🟢 Normal | -0.102 |  |
| 2026-12-09 21:02:06 | Siyambalanduwa (Heda Oya) | 2.53 | 🟢 Normal | -0.124 |  |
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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)