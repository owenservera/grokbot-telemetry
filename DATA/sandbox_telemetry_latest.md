# sandbox_telemetry_parse — 2026-12-21 14:35:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6634219 lines=14393
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6472 |
| `process_role_sample` | 6472 |
| `store_fuse_start` | 1437 |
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
| `chromeBrowserPssKb` | {'int': 6472} |
| `chromeGpuPssKb` | {'int': 6472} |
| `chromeOtherPssKb` | {'int': 6472} |
| `chromeProcesses` | {'int': 6472} |
| `chromeProfiles` | {'int': 6472} |
| `chromeRendererMaxPssKb` | {'int': 6472} |
| `chromeRendererPssKb` | {'int': 6472} |
| `chromeRenderers` | {'int': 6472} |
| `chromeTabs` | {'int': 6472} |
| `chromeTabsProbedProfiles` | {'int': 6472} |
| `chromeUtilityPssKb` | {'int': 6472} |
| `desktopPssKb` | {'int': 6472} |
| `hostPssKb` | {'int': 6472} |
| `kind` | {'str': 6472} |
| `memAvailableKb` | {'int': 6472} |
| `memTotalKb` | {'int': 6472} |
| `otherPssKb` | {'int': 6472} |
| `processes` | {'int': 6472} |
| `pssFallbackProcesses` | {'int': 6472} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6472} |
| `boundedLogPssKb` | {'int': 6472} |
| `boxNodeOtherPssKb` | {'int': 6472} |
| `cookiePersistPssKb` | {'int': 6472} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6472} |
| `execDaemonWindowProcesses` | {'int': 6472} |
| `execDaemonWindowPssKb` | {'int': 6472} |
| `kind` | {'str': 6472} |
| `playwrightServerPssKb` | {'int': 6472} |
| `playwrightWorkerPssKb` | {'int': 6472} |
| `sandHostPssKb` | {'int': 6472} |
| `sessionSyncPssKb` | {'int': 6472} |
| `supervisorPssKb` | {'int': 6472} |
| `uaGovernorPssKb` | {'int': 6472} |
| `unrecognizedNodeProcesses` | {'int': 6472} |
| `unrecognizedNodePssKb` | {'int': 6472} |
| `webBotAuthPssKb` | {'int': 6472} |
| `windowRouterPssKb` | {'int': 6472} |
| `xfcePanelPssKb` | {'int': 6472} |
| `xvfbPssKb` | {'int': 6472} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1437} |
| `kind` | {'str': 1437} |
| `source` | {'str': 1437} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6472 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
