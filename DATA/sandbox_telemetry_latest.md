# sandbox_telemetry_parse — 2026-12-23 03:30:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8164753 lines=17715
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7964 |
| `process_role_sample` | 7964 |
| `store_fuse_start` | 1775 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7964} |
| `chromeGpuPssKb` | {'int': 7964} |
| `chromeOtherPssKb` | {'int': 7964} |
| `chromeProcesses` | {'int': 7964} |
| `chromeProfiles` | {'int': 7964} |
| `chromeRendererMaxPssKb` | {'int': 7964} |
| `chromeRendererPssKb` | {'int': 7964} |
| `chromeRenderers` | {'int': 7964} |
| `chromeTabs` | {'int': 7964} |
| `chromeTabsProbedProfiles` | {'int': 7964} |
| `chromeUtilityPssKb` | {'int': 7964} |
| `desktopPssKb` | {'int': 7964} |
| `hostPssKb` | {'int': 7964} |
| `kind` | {'str': 7964} |
| `memAvailableKb` | {'int': 7964} |
| `memTotalKb` | {'int': 7964} |
| `otherPssKb` | {'int': 7964} |
| `processes` | {'int': 7964} |
| `pssFallbackProcesses` | {'int': 7964} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7964} |
| `boundedLogPssKb` | {'int': 7964} |
| `boxNodeOtherPssKb` | {'int': 7964} |
| `cookiePersistPssKb` | {'int': 7964} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7964} |
| `execDaemonWindowProcesses` | {'int': 7964} |
| `execDaemonWindowPssKb` | {'int': 7964} |
| `kind` | {'str': 7964} |
| `playwrightServerPssKb` | {'int': 7964} |
| `playwrightWorkerPssKb` | {'int': 7964} |
| `sandHostPssKb` | {'int': 7964} |
| `sessionSyncPssKb` | {'int': 7964} |
| `supervisorPssKb` | {'int': 7964} |
| `uaGovernorPssKb` | {'int': 7964} |
| `unrecognizedNodeProcesses` | {'int': 7964} |
| `unrecognizedNodePssKb` | {'int': 7964} |
| `webBotAuthPssKb` | {'int': 7964} |
| `windowRouterPssKb` | {'int': 7964} |
| `xfcePanelPssKb` | {'int': 7964} |
| `xvfbPssKb` | {'int': 7964} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1775} |
| `kind` | {'str': 1775} |
| `source` | {'str': 1775} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7964 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
