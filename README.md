# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_18:04:06-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,160 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 18:04:06 | Norwood (Kelani Ganga) | 1.22 | 🟢 Normal | 0.239 | 🔺 Rising |
| 2026-12-27 18:03:33 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-27 18:03:26 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:03:07 | Giriulla (Maha Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:55 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:54 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 18:02:54 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:46 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:35 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:27 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | -0.017 |  |
| 2026-12-27 18:02:24 | Siyambalanduwa (Heda Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-27 18:02:14 | Katharagama (Menik Ganga) | 0.22 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.40 | 🟢 Normal | -0.088 |  |
| 2026-12-27 18:02:00 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:45 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:44 | Ellagawa (Kalu Ganga) | 4.89 | 🟢 Normal | -0.040 |  |
| 2026-12-27 18:01:37 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | -0.011 |  |
| 2026-12-27 18:01:36 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.075 |  |
| 2026-12-27 18:01:35 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:27 | Rathnapura (Kalu Ganga) | 1.65 | 🟢 Normal | 0.201 | 🔺 Rising |
| 2026-12-27 18:01:14 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:00:51 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:00:39 | Manampitiya (Mahaweli Ganga) | 2.42 | 🟢 Normal | -0.070 |  |
| 2026-12-27 18:00:37 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-27 18:00:33 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:00:31 | Thanthirimale (Malwathu Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 18:00:26 | Thaldena (Mahaweli Ganga) | 0.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-27 18:00:17 | Putupaula (Kalu Ganga) | 0.82 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-27 18:00:08 | Nakkala (Kumbukkan Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-27 17:27:01 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | -0.017 |  |
| 2026-12-27 17:18:42 | Katharagama (Menik Ganga) | 0.22 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 18:04:06 | Norwood (Kelani Ganga) | 1.22 | 🟢 Normal | 0.239 | 🔺 Rising |
| 2026-12-27 18:01:27 | Rathnapura (Kalu Ganga) | 1.65 | 🟢 Normal | 0.201 | 🔺 Rising |
| 2026-12-27 17:10:13 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.194 | 🔺 Rising |
| 2026-12-27 17:02:18 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-12-27 18:00:17 | Putupaula (Kalu Ganga) | 0.82 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-27 18:03:33 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-27 18:00:26 | Thaldena (Mahaweli Ganga) | 0.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-27 18:00:31 | Thanthirimale (Malwathu Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 18:02:54 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 18:02:35 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:54 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:00 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:03:07 | Giriulla (Maha Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:45 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 17:07:57 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:03:26 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:00:51 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:14 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:14 | Katharagama (Menik Ganga) | 0.22 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:46 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 17:05:57 | Holombuwa (Kelani Ganga) | 0.47 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:55 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:00:33 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:35 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-27 17:01:31 | Padiyathalawa (Maduru Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-27 18:00:08 | Nakkala (Kumbukkan Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-27 18:02:24 | Siyambalanduwa (Heda Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-27 18:00:37 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-27 18:01:37 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | -0.011 |  |
| 2026-12-27 17:04:34 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | -0.011 |  |
| 2026-12-27 18:02:27 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | -0.017 |  |
| 2026-12-27 17:10:42 | Panadugama (Nilwala Ganga) | 3.35 | 🟢 Normal | -0.019 |  |
| 2026-12-27 17:05:44 | Magura (Kalu Ganga) | 1.64 | 🟢 Normal | -0.034 |  |
| 2026-12-27 17:10:43 | Dunamale (Aththanagalu Oya) | 1.18 | 🟢 Normal | -0.035 |  |
| 2026-12-27 18:01:44 | Ellagawa (Kalu Ganga) | 4.89 | 🟢 Normal | -0.040 |  |
| 2026-12-27 18:00:39 | Manampitiya (Mahaweli Ganga) | 2.42 | 🟢 Normal | -0.070 |  |
| 2026-12-27 18:01:36 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.075 |  |
| 2026-12-27 18:02:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.40 | 🟢 Normal | -0.088 |  |
| 2026-12-27 17:11:58 | Peradeniya (Mahaweli Ganga) | 1.80 | 🟢 Normal | -0.088 |  |

## River Water Level Charts by Station

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)