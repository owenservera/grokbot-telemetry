# sandbox_telemetry_parse — 2026-12-18 19:08:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6064060 lines=13162
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5914 |
| `process_role_sample` | 5914 |
| `store_fuse_start` | 1324 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 5914} |
| `chromeGpuPssKb` | {'int': 5914} |
| `chromeOtherPssKb` | {'int': 5914} |
| `chromeProcesses` | {'int': 5914} |
| `chromeProfiles` | {'int': 5914} |
| `chromeRendererMaxPssKb` | {'int': 5914} |
| `chromeRendererPssKb` | {'int': 5914} |
| `chromeRenderers` | {'int': 5914} |
| `chromeTabs` | {'int': 5914} |
| `chromeTabsProbedProfiles` | {'int': 5914} |
| `chromeUtilityPssKb` | {'int': 5914} |
| `desktopPssKb` | {'int': 5914} |
| `hostPssKb` | {'int': 5914} |
| `kind` | {'str': 5914} |
| `memAvailableKb` | {'int': 5914} |
| `memTotalKb` | {'int': 5914} |
| `otherPssKb` | {'int': 5914} |
| `processes` | {'int': 5914} |
| `pssFallbackProcesses` | {'int': 5914} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5914} |
| `boundedLogPssKb` | {'int': 5914} |
| `boxNodeOtherPssKb` | {'int': 5914} |
| `cookiePersistPssKb` | {'int': 5914} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5914} |
| `execDaemonWindowProcesses` | {'int': 5914} |
| `execDaemonWindowPssKb` | {'int': 5914} |
| `kind` | {'str': 5914} |
| `playwrightServerPssKb` | {'int': 5914} |
| `playwrightWorkerPssKb` | {'int': 5914} |
| `sandHostPssKb` | {'int': 5914} |
| `sessionSyncPssKb` | {'int': 5914} |
| `supervisorPssKb` | {'int': 5914} |
| `uaGovernorPssKb` | {'int': 5914} |
| `unrecognizedNodeProcesses` | {'int': 5914} |
| `unrecognizedNodePssKb` | {'int': 5914} |
| `webBotAuthPssKb` | {'int': 5914} |
| `windowRouterPssKb` | {'int': 5914} |
| `xfcePanelPssKb` | {'int': 5914} |
| `xvfbPssKb` | {'int': 5914} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1324} |
| `kind` | {'str': 1324} |
| `source` | {'str': 1324} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5914 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
