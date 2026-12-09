# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_02:12:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,326 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Moragaswewa — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 02:12:25 | Moraketiya (Walawe Ganga) | 2.65 | 🟢 Normal | -0.019 |  |
| 2026-12-10 02:10:34 | Moragaswewa (Deduru Oya) | 6.60 | 🟠 Minor Flood | -0.024 |  |
| 2026-12-10 02:10:00 | Thaldena (Mahaweli Ganga) | 1.58 | 🟢 Normal | -0.036 |  |
| 2026-12-10 02:09:05 | Magura (Kalu Ganga) | 1.59 | 🟢 Normal | -36.000 |  |
| 2026-12-10 02:09:04 | Magura (Kalu Ganga) | 1.60 | 🟢 Normal | -36.000 |  |
| 2026-12-10 02:08:45 | Dunamale (Aththanagalu Oya) | 2.26 | 🟢 Normal | -0.028 |  |
| 2026-12-10 02:06:00 | Katharagama (Menik Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 02:05:16 | Siyambalanduwa (Heda Oya) | 1.95 | 🟢 Normal | -0.019 |  |
| 2026-12-10 02:05:10 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-10 02:05:04 | Badalgama (Maha Oya) | 4.27 | 🟢 Normal | -0.039 |  |
| 2026-12-10 02:04:51 | Ellagawa (Kalu Ganga) | 5.94 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-10 02:04:47 | Holombuwa (Kelani Ganga) | 1.28 | 🟢 Normal | -0.024 |  |
| 2026-12-10 02:04:26 | Nakkala (Kumbukkan Oya) | 2.38 | 🟢 Normal | -0.078 |  |
| 2026-12-10 02:03:51 | Peradeniya (Mahaweli Ganga) | 3.55 | 🟢 Normal | -0.104 |  |
| 2026-12-10 02:03:35 | Horowpothana (Yan Oya) | 7.40 | 🟡 Alert | -0.015 |  |
| 2026-12-10 02:03:19 | Giriulla (Maha Oya) | 3.31 | 🟢 Normal | -0.051 |  |
| 2026-12-10 02:03:15 | Rathnapura (Kalu Ganga) | 2.41 | 🟢 Normal | -0.115 |  |
| 2026-12-10 02:03:07 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-10 02:03:01 | Deraniyagala (Kelani Ganga) | 0.66 | 🟢 Normal | -25.846 |  |
| 2026-12-10 02:02:22 | Deraniyagala (Kelani Ganga) | 0.94 | 🟢 Normal | -25.846 |  |
| 2026-12-10 02:02:06 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-10 02:01:58 | Thanamalwila (Kirindi Oya) | 1.76 | 🟢 Normal | 1.895 | 🔺 Rising |
| 2026-12-10 02:01:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.66 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-10 02:01:39 | Thanamalwila (Kirindi Oya) | 1.75 | 🟢 Normal | 1.895 | 🔺 Rising |
| 2026-12-10 02:01:29 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-10 02:01:21 | Kuda Oya (Kirindi Oya) | 1.89 | 🟢 Normal | -0.030 |  |
| 2026-12-10 02:01:11 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | -0.050 |  |
| 2026-12-10 02:01:05 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-10 02:00:35 | Thawalama (Gin Ganga) | 1.77 | 🟢 Normal | -0.013 |  |
| 2026-12-10 02:00:33 | Nawalapitiya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.005 |  |
| 2026-12-10 02:00:26 | Glencourse (Kelani Ganga) | 10.70 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 02:10:34 | Moragaswewa (Deduru Oya) | 6.60 | 🟠 Minor Flood | -0.024 |  |
| 2026-12-09 18:01:23 | Thanthirimale (Malwathu Oya) | 5.26 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-10 02:01:05 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-10 02:03:35 | Horowpothana (Yan Oya) | 7.40 | 🟡 Alert | -0.015 |  |
| 2026-12-09 18:02:25 | Galgamuwa (Mee Oya) | 5.18 | 🟡 Alert | -0.118 |  |
| 2026-12-10 02:01:58 | Thanamalwila (Kirindi Oya) | 1.76 | 🟢 Normal | 1.895 | 🔺 Rising |
| 2026-12-10 01:07:15 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | 0.137 | 🔺 Rising |
| 2026-12-10 02:01:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.66 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-10 01:40:45 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-10 02:02:06 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-10 02:04:51 | Ellagawa (Kalu Ganga) | 5.94 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-10 02:00:26 | Glencourse (Kelani Ganga) | 10.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 02:03:07 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-10 02:05:10 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-10 02:01:29 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-10 01:03:44 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-10 02:06:00 | Katharagama (Menik Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 00:03:25 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-10 02:00:33 | Nawalapitiya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.005 |  |
| 2026-12-10 00:07:09 | Baddegama (Gin Ganga) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-10 02:00:35 | Thawalama (Gin Ganga) | 1.77 | 🟢 Normal | -0.013 |  |
| 2026-12-10 00:22:21 | Panadugama (Nilwala Ganga) | 4.24 | 🟢 Normal | -0.018 |  |
| 2026-12-10 02:05:16 | Siyambalanduwa (Heda Oya) | 1.95 | 🟢 Normal | -0.019 |  |
| 2026-12-10 02:12:25 | Moraketiya (Walawe Ganga) | 2.65 | 🟢 Normal | -0.019 |  |
| 2026-12-10 02:04:47 | Holombuwa (Kelani Ganga) | 1.28 | 🟢 Normal | -0.024 |  |
| 2026-12-10 02:08:45 | Dunamale (Aththanagalu Oya) | 2.26 | 🟢 Normal | -0.028 |  |
| 2026-12-10 02:01:21 | Kuda Oya (Kirindi Oya) | 1.89 | 🟢 Normal | -0.030 |  |
| 2026-12-10 02:10:00 | Thaldena (Mahaweli Ganga) | 1.58 | 🟢 Normal | -0.036 |  |
| 2026-12-10 02:05:04 | Badalgama (Maha Oya) | 4.27 | 🟢 Normal | -0.039 |  |
| 2026-12-10 01:06:35 | Hanwella (Kelani Ganga) | 2.38 | 🟢 Normal | -0.040 |  |
| 2026-12-10 02:01:11 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | -0.050 |  |
| 2026-12-10 02:03:19 | Giriulla (Maha Oya) | 3.31 | 🟢 Normal | -0.051 |  |
| 2026-12-10 02:04:26 | Nakkala (Kumbukkan Oya) | 2.38 | 🟢 Normal | -0.078 |  |
| 2026-12-10 02:03:51 | Peradeniya (Mahaweli Ganga) | 3.55 | 🟢 Normal | -0.104 |  |
| 2026-12-10 02:03:15 | Rathnapura (Kalu Ganga) | 2.41 | 🟢 Normal | -0.115 |  |
| 2026-12-09 18:01:31 | Weraganthota (Mahaweli Ganga) | 3.95 | 🟢 Normal | -0.278 |  |
| 2026-12-10 02:03:01 | Deraniyagala (Kelani Ganga) | 0.66 | 🟢 Normal | -25.846 |  |
| 2026-12-10 02:09:05 | Magura (Kalu Ganga) | 1.59 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)